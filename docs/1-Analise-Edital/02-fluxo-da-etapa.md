# 02 — Fluxo da Etapa: Análise do Edital

Oito estágios. **[D]** determinístico (código) · **[L]** LLM · **[H]** humano.

Cada estágio declara entradas, saídas, responsável e — o mais importante — **o que acontece quando falha**. Um pipeline se define menos pelo caminho feliz que pelo comportamento diante do documento ruim, que é a maioria.

```
[1] Recepção ──[2] Normalização ──[3] Inventário documental
    do lote         PDF→texto          (portão)
      [D]              [D]               [D]+[H]
                                            │
                                            ▼
                                   [4] Indexação e recorte  [D]
                                            │
         ═══════════════════════════════════╪═══════════════════════
         ║  TRANSAÇÃO — executa inteira ou não executa            ║
         ║                                  ▼                      ║
         ║   [5] MODO 1  ──────────────►  [6] MODO 2              ║
         ║   19 campos de preço  [L]      parecer estratégico [L] ║
         ═══════════════════════════════════╪═══════════════════════
                                            ▼
                        [7] Verificação mecânica  [D]
                                            │
                                            ▼
                        [8] Entrega, score e decisão  [D]+[H]
```

---

## [1] Recepção do lote **[D]**

**Entrada:** pasta de arquivos, ou identificação de certame para download via PNCP.
**Saída:** lote com `certame_id`, origem, e SHA-256 por arquivo.

Qualquer que seja a origem, o produto é o mesmo. O `certame_id` é derivado dos documentos — órgão, modalidade, número, ano — para que uma retificação baixada depois se ligue ao edital original sem intervenção.

| Falha | Comportamento |
|---|---|
| Pasta vazia | Para e informa. Não há o que analisar |
| Arquivo corrompido ou ilegível | Registra no lote com `extracao: falhou` e segue. O arquivo permanece no inventário |
| Certame não encontrado no PNCP | Informa e oferece o caminho de upload manual |
| Dois arquivos com o mesmo hash | Mantém um, registra a duplicata. Documentos repetidos entre pastas são comuns |
| `certame_id` não derivável | Pede confirmação ao usuário. Não inventa identificador |

---

## [2] Normalização **[D]**

**Entrada:** lote.
**Saída:** texto navegável por arquivo, paginado; estado de extração por arquivo.

Converte preservando tabelas — é onde está a maior parte dos dados de custo — e registra **página impressa e página do PDF como campos distintos**. O analista cita a primeira; a conferência do estágio 7 usa a segunda.

| Falha | Comportamento |
|---|---|
| PDF escaneado sem camada de texto | Encaminha para OCR; marca `extracao: ocr` |
| OCR de baixa qualidade | Marca `extracao: degradada` e **gera lacuna**. A ausência de um achado nesse arquivo deixa de ser interpretável como ausência no edital |
| Tabela que não converte | Preserva o texto bruto da região e sinaliza. Perder a tabela em silêncio seria perder a planilha de postos |
| Paginação ausente ou inconsistente | Usa só a página do PDF e registra que a página impressa é indisponível |
| Arquivo protegido por senha | `extracao: falhou`, com lacuna |

**Regra:** extração degradada é sempre declarada. Esta é a origem do RNF-08.

---

## [3] Inventário documental **[D]** + **[H]**

**Entrada:** lote normalizado.
**Saída:** tabela de cobertura; decisão de prosseguir ou aguardar.

Classifica cada arquivo por tipo e confere a presença do conjunto que sustenta o cruzamento:

| Documento | Papel no cruzamento |
|---|---|
| Edital | Regras do certame |
| TR / Projeto Básico | Objeto, postos, especificações |
| ETP | Motivação das exigências — onde se checa se uma restrição tem estudo |
| Planilha estimativa | Base de exequibilidade |
| Pesquisa de preços | Confronto com o teto do edital |
| Minuta | Obrigações, penalidades, matriz de riscos |
| Retificações | Podem alterar qualquer um dos anteriores |

Documentos frequentemente vêm **consolidados em um único PDF**. A classificação precisa reconhecer o TR dentro do edital único e citá-lo corretamente: `(TR dentro do Edital único, item 9.25, pág. 40)`.

| Falha | Comportamento |
|---|---|
| Documento obrigatório ausente | **Para.** Devolve a cobertura e pergunta: enviar o faltante ou prosseguir com lacuna declarada |
| Usuário opta por prosseguir | Registra quem decidiu e quando; a lacuna acompanha o dossiê até o fim |
| Tipo de documento não identificável | Marca `outro` e lista para conferência humana. Não descarta |
| Retificação detectada | Sinaliza com destaque — pode invalidar análise anterior do mesmo certame |

A parada é o ponto onde a ferramenta se recusa a produzir cobertura aparente sobre material incompleto.

---

## [4] Indexação e recorte **[D]**

**Entrada:** texto normalizado.
**Saída:** índice consultável; para cada alvo de análise, trechos candidatos com localizador.

Serve aos dois requisitos em tensão de uma vez: o modelo processa trechos, e o localizador vem do recorte — não da memória do modelo.

| Falha | Comportamento |
|---|---|
| Nenhum trecho candidato para um campo | O campo segue para o estágio 5 como `nao_localizado`. Não se inventa recorte |
| Candidatos demais | Aplica limite e **registra o truncamento**. Corte silencioso faz parecer cobertura o que foi amostragem |
| Índice falha ao construir | Para a etapa. Sem índice não há localizador, e sem localizador não há entrega |

---

## [5] MODO 1 — levantamento para composição de preços **[L]**

**Entrada:** trechos candidatos por campo.
**Saída:** 19 campos extraídos, cada um com valor, trecho, localizador, estado e confiança.

Especificação em `03-modo-1-composicao-precos.md`. Campos independentes são extraídos em paralelo — é a principal alavanca de tempo da etapa.

| Falha | Comportamento |
|---|---|
| Campo não encontrado no recorte | `nao_localizado`, com registro de onde se procurou |
| Edital silente sobre o tema | `sem_previsao` — distinto de não localizado, e a distinção importa para quem precifica |
| Valor ambíguo entre dois trechos | Registra ambos, marca `confianca: baixa` e gera sinalização de contradição. Contradição entre cláusulas é, ela mesma, achado relevante |
| Lista parcialmente ilegível | Enumera o legível e declara lacuna sobre o restante. Nunca completa a lista por conta própria |
| Modelo devolve estrutura inválida | Repete a chamada; persistindo, marca o campo como falha e segue. Um campo não derruba a extração inteira |

---

## [6] MODO 2 — parecer estratégico **[L]**

**Entrada:** campos do MODO 1 + índice.
**Saída:** parecer por eixo, custos ocultos, achados, descartes, sinalizações jurídicas.

Especificação em `04-modo-2-parecer-estrategico.md`. Consome o que o MODO 1 extraiu; consulta o índice apenas para o que precisa a mais. Não relê o edital integralmente — esse reuso é o que torna o estágio barato.

| Falha | Comportamento |
|---|---|
| MODO 1 com campos críticos faltando | Produz o parecer sobre o disponível e **marca as dimensões afetadas como não avaliadas**. Não estima o que falta |
| CCT citada mas não disponível | Registra a citação, marca a validação de piso como pendente e sinaliza que depende de fonte externa |
| Planilha estimativa ausente | A dimensão de margem fica não avaliada. Sem base, não há exequibilidade a julgar |
| Modelo tende a fundamentar juridicamente | Contido por RF-10 e conferido no estágio 7. Sinalização, não tese |

---

## [7] Verificação mecânica **[D]**

**Entrada:** saídas dos estágios 5 e 6.
**Saída:** itens aprovados, itens reprovados convertidos em pendência, relatório de conferência.

Sem LLM. Executa:

| Conferência | Reprovação resulta em |
|---|---|
| Trecho citado existe literalmente no texto-fonte | Item vira pendência; não entra como afirmação |
| Localizador aponta a página correta | Localizador removido; item rebaixado a `confianca: baixa` |
| Referência jurídica tem teor no material | Marca *verificação externa pendente* |
| Ausência de PII na saída | Remove ou substitui pelo canal institucional |
| Os 19 campos presentes com estado | Campo ausente vira `nao_localizado` explícito |
| Nenhuma peça redigida | Bloqueia a entrega e reporta |

| Falha | Comportamento |
|---|---|
| Alta taxa de reprovação de citações | **Bloqueia a entrega** e reporta. Sinaliza regressão de prompt, de skill ou de modelo — não é caso de entregar o que sobrou |
| Reprovações pontuais | Convertidas em pendência; o dossiê segue, declarando-as |

---

## [8] Entrega, score e decisão **[D]** + **[H]**

**Entrada:** itens aprovados e pendências.
**Saída:** dossiê; decisão do analista registrada.

Ordem fixa do documento:

1. **Cobertura e lacunas** — abre pelo que não se sabe
2. Cabeçalho do certame
3. MODO 1 — os 19 campos
4. Parecer estratégico
5. Custos ocultos
6. Sinalizações para a etapa jurídica
7. Descartes
8. Recomendação com score decomposto
9. Proveniência

A cobertura abre o documento de propósito. Num dossiê de dezenas de páginas, o que fica no rodapé não é lido — e a lacuna é justamente o que o analista precisa saber antes de confiar no resto.

| Falha | Comportamento |
|---|---|
| Dimensões demais não avaliadas | Recomendação `indeterminado`, com a razão. Melhor nenhuma recomendação que uma construída sobre vazio |
| Analista decide contra a recomendação | Registrado sem atrito. É insumo de calibração, não exceção a justificar |

---

## Resumo de responsabilidades

| Estágio | Quem | Pode parar o fluxo? |
|---|---|---|
| 1 Recepção | Código | Sim — lote vazio |
| 2 Normalização | Código | Não — degrada e declara |
| 3 Inventário | Código + humano | **Sim — portão** |
| 4 Indexação | Código | Sim — falha de índice |
| 5 MODO 1 | LLM | Não |
| 6 MODO 2 | LLM | Não |
| 7 Verificação | Código | **Sim — reprovação massiva** |
| 8 Entrega | Código + humano | Não |

Três pontos de parada, todos por falta de base para prosseguir com honestidade. Nenhum por erro interno do modelo — isso é degradação declarada, não parada.
