# 03 — MODO 1: Levantamento para Composição de Preços

Os 19 campos objetivos que alimentam a planilha de custos e a decisão de participar. Derivados do questionário que o Comercial já usa e da skill `analise-editais-licitacoes`.

## Regras de extração

Três regras governam todos os campos. São as que separam um levantamento utilizável de um resumo.

### Extrair, não descrever
O valor é o **dado literal** do edital. `R$ 1,00`, não "intervalo mínimo do sistema". `seprol@funai.gov.br`, não "e-mail institucional". `CCT MTE nº DF000042/2025`, não "CCT do DF". Substituir dado existente por descrição genérica é defeito, não síntese.

### Enumerar listas integralmente
Uniformes, materiais, EPIs e postos são listados **item a item**, com quantidade e periodicidade quando o edital as fornece. É vedado condensar em "kit completo" ou "conjunto de uniformes".

A razão é aritmética: `Camisa social manga longa — 2 un / 12 meses` entra na planilha; "uniforme completo" não entra em lugar nenhum. Item não enumerado é item não precificado, e item não precificado vira prejuízo na execução.

### Nunca presumir
Dado ausente é `sem_previsao` ou `nao_localizado`, conforme o caso. Dedução necessária é marcada `inferido`, com a base explicada — nunca apresentada como texto do edital.

## Estados possíveis

| Estado | Significado | Efeito para quem precifica |
|---|---|---|
| `extraido` | Encontrado, com trecho e localizador | Usa o valor |
| `sem_previsao` | O edital é silente, e o silêncio é a resposta | Decide a premissa e a documenta |
| `nao_localizado` | Não encontrado; pode estar lá | **Precisa conferir manualmente** |
| `inferido` | Deduzido, com base explicada | Confere antes de usar |

A distinção entre `sem_previsao` e `nao_localizado` é a mais importante da tabela. A primeira é informação; a segunda é tarefa pendente. Colapsar as duas faz o analista precificar sobre uma lacuna achando que precifica sobre um silêncio.

---

## Os 19 campos

### Bloco A — Objeto e disputa

| # | Campo | Chave | O que extrair |
|---|---|---|---|
| 1 | Objeto | `objeto` | Descrição do que está sendo contratado |
| 2 | Adjudicação | `forma_adjudicacao` | Por item ou por lote/grupo, com a composição de cada lote |
| 3 | Modo de disputa | `modo_disputa` | Aberto, fechado, aberto-fechado |
| 4 | Intervalo de lances | `intervalo_lances` | **Valor ou percentual literal** |
| 5 | Prazo de impugnação | `prazo_impugnacao` | Data limite e prazo em dias úteis |
| 6 | Canal de impugnação | `canal_impugnacao` | E-mail ou sistema — endereço literal |

Os campos 5 e 6 são operacionalmente críticos: um prazo perdido fecha a porta da etapa jurídica inteira, por melhor que seja a análise. Merecem destaque no dossiê, não só presença.

O campo 4 alimenta diretamente a estratégia de lance — um degrau alto demais frente à margem da planilha é, ele próprio, candidato a sinalização.

### Bloco B — Mão de obra e condições de trabalho

| # | Campo | Chave | O que extrair |
|---|---|---|---|
| 7 | Insalubridade / periculosidade | `adicionais_risco` | Percentual **e** cargos afetados |
| 8 | Jornada | `jornada` | Horas semanais e diárias, dias, escala (12x36, 40h…) |
| 9 | CCT aplicável | `cct` | **Nº de registro MTE e sindicato, por cargo** |
| 10 | Substituto de férias | `substituto_ferias` | Se há previsão e qual o mecanismo — planilha, IMR, glosa |
| 11 | Uniformes | `uniformes` | **Lista:** peça · quantidade · periodicidade |
| 12 | Materiais e equipamentos | `materiais` | **Lista:** item · quantidade · periodicidade |
| 13 | EPI | `epi` | **Lista:** EPI/EPC · quantidade · periodicidade |
| 14 | Repactuação | `repactuacao` | Se há cláusula, qual o índice e qual a periodicidade |

Bloco mais pesado da planilha e principal fonte de custo oculto.

O campo 9 é o de maior impacto financeiro e o mais frágil: o piso salarial, os adicionais e os benefícios saem da CCT, não do edital. A skill prevê consulta a uma base de CCTs — hoje indisponível. Até que esteja, a validação do piso fica marcada como pendente externa, e isso precisa aparecer no dossiê. É o ponto fraco conhecido desta etapa.

Os campos 11, 12 e 13 são os que mais sofrem com a tentação de resumir — e os que mais custam quando resumidos.

### Bloco C — Habilitação e garantias

| # | Campo | Chave | O que extrair |
|---|---|---|---|
| 15 | Documentos de habilitação | `habilitacao` | **Exaustivo**, nas cinco categorias abaixo |
| 16 | Cotas PCD / jovem aprendiz | `cotas` | Se exige certidão ou apenas marcação no sistema |
| 17 | Garantia de proposta | `garantia_proposta` | Se exigida, qual o percentual |
| 18 | Seguro-garantia | `seguro_garantia` | Percentual |
| 19 | Conta vinculada | `conta_vinculada` | Se os encargos devem ser cotados |

#### Estrutura do campo 15

As cinco categorias são **estrutura de organização, não lista fechada**. Extrair exaustivamente o que o edital traz em cada uma; os valores concretos variam por edital e saem do edital analisado.

| Categoria | Tipicamente inclui |
|---|---|
| **Jurídica** | Documento de identidade, registro na Junta Comercial, ato constitutivo / estatuto / contrato social ou CCMEI |
| **Fiscal, social e trabalhista** | CNPJ, Certidão Conjunta RFB/PGFN, CRF/FGTS, CNDT, regularidade municipal/distrital. Podem ser substituídos por consulta ao SICAF |
| **Econômico-financeira** | Certidão negativa de falência; balanço e demonstrações com índices LG, LC e SG; capital mínimo quando índice inferior a 1,0; declaração de compromissos assumidos com DRE |
| **Técnico-operacional** | Atestados de capacidade técnica: tempo mínimo de experiência e quantitativo mínimo de postos |
| **Técnico-profissional** | Escolaridade e registro em conselho por cargo exigido |

Dois pontos da técnico-operacional precisam do número literal, porque são os que mais frequentemente inviabilizam a participação e os que mais frequentemente são candidatos a sinalização: **o tempo mínimo de experiência** e **o percentual ou quantitativo de postos exigido no atestado**. "Experiência compatível" não é extração — é a descrição genérica que a RF-07 proíbe.

---

## Saída

Cada campo produz um registro conforme o contrato Campo Extraído (`../00-projeto/04-contratos-de-dados.md`): chave, rótulo, valor, estado, trecho literal, localizador, confiança, conferência.

Campos de lista — 11, 12, 13 e 15 — produzem valor estruturado, com um registro por item, cada um com seu próprio localizador. Um uniforme citado na página 40 e outro na 112 não compartilham referência.

## Paralelismo

Os 19 campos são majoritariamente independentes e extraem em paralelo. As exceções:

- O campo 9 (CCT) condiciona a validação de piso no MODO 2.
- O campo 2 (adjudicação por item ou lote) condiciona a leitura dos campos de quantitativo, porque o quantitativo exigido se mede contra o lote.

Fora isso, não há ordem obrigatória — o que torna o estágio 5 a parte mais paralelizável de toda a etapa.
