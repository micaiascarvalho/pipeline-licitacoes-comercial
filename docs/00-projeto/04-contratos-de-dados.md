# 04 — Contratos de Dados

Estes esquemas são a interface que a implementação deve honrar — CLI hoje, API depois. Estão descritos como estrutura lógica, não como schema de uma tecnologia específica; a escolha de formato e persistência é da fase de implementação.

Regra geral: **todo dado que vira afirmação no dossiê carrega sua origem.** Se um campo não tem como apontar de onde veio, ele não deveria existir.

---

## Certame

Unidade de agregação. Um certame tem um lote de arquivos, um registro de execução e zero ou mais dossiês.

| Campo | Tipo | Notas |
|---|---|---|
| `id` | texto | Identificador estável: órgão + modalidade + número + ano |
| `orgao` | texto | Nome do órgão promotor |
| `modalidade` | texto | Pregão eletrônico, concorrência etc. |
| `numero` / `ano` | texto / inteiro | Número do edital |
| `processo_administrativo` | texto | Número do processo interno do órgão |
| `objeto` | texto | Descrição sucinta, extraída |
| `valor_estimado` | decimal · nulo | Pode não constar |
| `data_sessao` | data-hora · nulo | |
| `criado_em` | data-hora | |

O `id` precisa ser derivável dos documentos e estável entre execuções — é por ele que uma retificação se liga ao edital original.

---

## Lote de certame

Resultado da recepção. Idêntico qualquer que seja a origem dos arquivos.

| Campo | Tipo | Notas |
|---|---|---|
| `certame_id` | texto | |
| `origem` | enum | `upload_manual` · `pncp` — extensível por adaptador |
| `obtido_em` | data-hora | |
| `arquivos` | lista de Arquivo | |

### Arquivo

| Campo | Tipo | Notas |
|---|---|---|
| `nome` | texto | Nome original, preservado |
| `sha256` | texto | Identidade do conteúdo; base do cache e da auditoria |
| `tipo_documento` | enum · nulo | `edital` · `tr` · `etp` · `planilha` · `pesquisa_precos` · `minuta` · `retificacao` · `outro` · nulo quando não classificado |
| `paginas` | inteiro · nulo | |
| `extracao` | enum | `integral` · `degradada` · `ocr` · `falhou` |
| `paginas_sem_texto` | lista de inteiros | Alimenta o aviso de extração degradada |

`extracao` nunca é omitido. Um arquivo cuja extração falhou permanece no lote com o estado registrado — some do texto, não do inventário.

---

## Localizador

Estrutura que todo trecho citado carrega. É o átomo da rastreabilidade.

| Campo | Tipo | Notas |
|---|---|---|
| `documento` | texto | Como o analista o chama: "Edital", "TR", "Minuta" |
| `arquivo_sha256` | texto | A qual arquivo físico pertence |
| `item` | texto · nulo | Item ou cláusula, quando existir |
| `pagina_impressa` | inteiro · nulo | A que o analista vê no rodapé |
| `pagina_pdf` | inteiro | A que o verificador usa |

As duas páginas são campos distintos e ambos obrigatórios quando disponíveis. Confundi-las é o erro que inviabiliza a conferência — o analista cita uma, o código confere a outra.

Representação textual no dossiê: `(Edital, item 6.8, pág. 9)`.

---

## Campo extraído

Saída unitária de um estágio de extração. Formato comum a qualquer etapa.

| Campo | Tipo | Notas |
|---|---|---|
| `chave` | texto | Identificador do campo (ex.: `modo_disputa`) |
| `rotulo` | texto | Nome legível |
| `valor` | texto · estruturado · nulo | O dado literal; lista quando o campo é enumerável |
| `estado` | enum | `extraido` · `sem_previsao` · `nao_localizado` · `inferido` |
| `trecho` | texto · nulo | Transcrição literal que sustenta o valor |
| `localizador` | Localizador · nulo | |
| `confianca` | enum | `alta` · `media` · `baixa` |
| `conferencia` | enum | `aprovada` · `reprovada` · `nao_aplicavel` — preenchido no estágio 7 |

Distinções que o `estado` precisa manter separadas, porque significam coisas diferentes para quem precifica:

- `sem_previsao` — o edital é silente, e o silêncio é a resposta.
- `nao_localizado` — não foi encontrado; pode estar lá.
- `inferido` — deduzido, com a base explicada. Nunca apresentado como texto do edital.

Um campo `extraido` sem `trecho` e sem `localizador` é inválido e não deve passar do estágio 7.

---

## Achado

Observação com consequência — risco, custo oculto, candidato a impugnação.

| Campo | Tipo | Notas |
|---|---|---|
| `id` | texto | Estável entre execuções, para citar em discussão |
| `titulo` | texto | |
| `grupo` | texto | Agrupamento temático da etapa |
| `trecho` | texto | Transcrição literal |
| `localizador` | Localizador | |
| `confronto` | lista de Localizador | Outros pontos do material com que o trecho foi cruzado |
| `efeito` | texto | Consequência concreta para a Servfaz |
| `classificacao` | enum | Definida pela etapa |
| `severidade` | enum | `alta` · `media` · `baixa` |
| `contraponto` | texto · nulo | Melhor argumento da Administração |
| `prova_pendente` | texto · nulo | Verificação externa necessária |
| `conferencia` | enum | `aprovada` · `reprovada` |

`contraponto` e `prova_pendente` não são ornamento. Um achado sem contraponto examinado é uma tese que ainda não foi testada — e é assim que se produz impugnação que não se sustenta.

---

## Descarte

Candidato examinado e rejeitado. Entregável, não resíduo.

| Campo | Tipo | Notas |
|---|---|---|
| `id` | texto | |
| `titulo` | texto | O que se cogitou |
| `localizador` | Localizador | |
| `motivo` | texto | Por que não se sustenta |

Serve para que o analista não refaça o exame, e para tornar visível o trabalho de contenção — um pipeline que nunca descarta nada está aceitando tudo.

---

## Lacuna

| Campo | Tipo | Notas |
|---|---|---|
| `tipo` | enum | `documento_ausente` · `extracao_degradada` · `campo_nao_localizado` · `etapa_dispensada` |
| `descricao` | texto | |
| `impacto` | texto | O que deixou de ser avaliado por causa dela |
| `decidido_por` | texto · nulo | Quando houve decisão humana de prosseguir |

---

## Dossiê

Produto de uma etapa.

| Campo | Tipo | Notas |
|---|---|---|
| `certame_id` | texto | |
| `etapa` | texto | |
| `gerado_em` | data-hora | |
| `cobertura` | lista de Lacuna | Abre o documento |
| `campos` | lista de Campo extraído | |
| `achados` | lista de Achado | |
| `descartes` | lista de Descarte | |
| `score` | Score · nulo | Nulo quando a etapa não produz recomendação |
| `proveniencia` | Proveniência | |

### Proveniência

| Campo | Tipo |
|---|---|
| `skills` | lista de `{nome, sha}` |
| `versao_prompt` | texto |
| `modelo` | texto |
| `versao_pipeline` | texto |

Sem proveniência não há reprodutibilidade: uma divergência entre duas execuções precisa ser atribuível a uma mudança identificada.

### Score

| Campo | Tipo | Notas |
|---|---|---|
| `recomendacao` | enum | `go` · `go_com_ressalva` · `no_go` · `indeterminado` |
| `dimensoes` | lista de Dimensão | |
| `justificativa` | texto | |

### Dimensão

| Campo | Tipo | Notas |
|---|---|---|
| `nome` | texto | |
| `nota` | número · nulo | Nulo quando não avaliada |
| `estado` | enum | `avaliada` · `nao_avaliada` |
| `evidencias` | lista de ref. a Achado/Campo | O que produziu a nota |

Dimensão `nao_avaliada` nunca recebe valor neutro. Ver `1-Analise-Edital/05-modelo-de-score.md`.

---

## Registro de execução

Esquema em `03-modelo-de-etapas.md`. É a estrutura que responde o que rodou, o que foi dispensado, por quem e quando.

---

## Fronteira entre etapas

O que uma etapa entrega à seguinte:

- **O lote normalizado e o índice** — nunca reextraídos.
- **Os campos extraídos**, com estado e localizador.
- **As sinalizações** — observações marcadas como relevantes para uma etapa específica, sem desenvolvimento. A Análise do Edital sinaliza candidatos à Análise Jurídica; não os fundamenta, porque fundamentar é trabalho da etapa seguinte.
- **As lacunas** — carregadas adiante, porque uma lacuna documental afeta todas as etapas, não só aquela em que foi detectada.

Definir esta fronteira agora, com uma etapa implementada, é o que evita reescrever o contrato quando a segunda chegar.
