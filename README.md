# pipeline-licitacoes-comercial

Planejamento e implementação da ferramenta de análise automatizada de editais da célula de licitações da Servfaz.

## Por que este repositório existe separado

Existem dois repositórios com papéis distintos e que não devem se misturar:

| Repositório | Papel |
|---|---|
| `analise-editais-licitacoes-skill` | **Fábrica de skills.** Criação, modificação e avaliação das skills de análise e de impugnação. Não contém aplicação. |
| `pipeline-licitacoes-comercial` (este) | **Ferramenta.** Requisitos, desenho do pipeline e, nas fases seguintes, o código da aplicação. |

A separação é deliberada: uma skill evolui por critério de qualidade de análise, medido por evals e gabaritos; a ferramenta evolui por critério de produto, medido por tempo de ciclo e adoção. Misturar os dois faria cada release de skill arrastar a aplicação e vice-versa.

## Como a ferramenta consome as skills

Por **cópia versionada com versão declarada**: as skills são copiadas para dentro deste repositório e o SHA de cada uma é registrado em todo dossiê gerado. Atualizar uma skill é um ato deliberado, porque cada troca exige re-avaliação antes de valer em produção. Ver `docs/00-projeto/06-governanca-de-skills.md`.

## Estado atual

**Fase de levantamento de requisitos e desenho.** Não há código. O entregável desta fase é a documentação abaixo, que funciona como contrato para a implementação.

## Documentação

```
docs/
├── 00-projeto/          transversal — vale para todas as etapas do processo
└── 1-Analise-Edital/    específico da primeira etapa automatizada
```

### `docs/00-projeto/` — transversal

| Documento | Conteúdo |
|---|---|
| [01-visao-e-escopo.md](docs/00-projeto/01-visao-e-escopo.md) | Problema, metas, delimitação, fora-de-escopo, glossário |
| [02-arquitetura-do-pipeline.md](docs/00-projeto/02-arquitetura-do-pipeline.md) | Arquitetura, estágios comuns, fronteira código×LLM, API-first |
| [03-modelo-de-etapas.md](docs/00-projeto/03-modelo-de-etapas.md) | Etapas como transações, opcionalidade, registro de dispensa |
| [04-contratos-de-dados.md](docs/00-projeto/04-contratos-de-dados.md) | Esquemas do lote, do campo extraído, do dossiê e do registro de execução |
| [05-requisitos-nao-funcionais.md](docs/00-projeto/05-requisitos-nao-funcionais.md) | Tempo, rastreabilidade, reprodutibilidade, segurança, observabilidade |
| [06-governanca-de-skills.md](docs/00-projeto/06-governanca-de-skills.md) | Política de cópia versionada e gatilho de re-avaliação |
| [07-divida-tecnica-herdada.md](docs/00-projeto/07-divida-tecnica-herdada.md) | Pendências no repo de skills a resolver antes de implementar |
| [08-questoes-abertas.md](docs/00-projeto/08-questoes-abertas.md) | Decisões bloqueadas por informação externa |

### `docs/1-Analise-Edital/` — primeira etapa

| Documento | Conteúdo |
|---|---|
| [01-requisitos.md](docs/1-Analise-Edital/01-requisitos.md) | Requisitos funcionais e critérios de aceite da etapa |
| [02-fluxo-da-etapa.md](docs/1-Analise-Edital/02-fluxo-da-etapa.md) | Os oito estágios, com falhas previstas e comportamento em cada uma |
| [03-modo-1-composicao-precos.md](docs/1-Analise-Edital/03-modo-1-composicao-precos.md) | Os 19 campos de levantamento para preço |
| [04-modo-2-parecer-estrategico.md](docs/1-Analise-Edital/04-modo-2-parecer-estrategico.md) | Eixos do parecer e sinalizações para a etapa jurídica |
| [05-modelo-de-score.md](docs/1-Analise-Edital/05-modelo-de-score.md) | Dimensões do Go/No-Go e como o score é explicado |
| [06-plano-de-validacao.md](docs/1-Analise-Edital/06-plano-de-validacao.md) | Baseline retrospectivo e piloto sombra |

## Convenção de pastas

Documentação transversal em `00-projeto/`. Cada etapa do processo automatizada ganha sua própria pasta numerada (`1-Analise-Edital/`, depois `2-Analise-Juridica/`, e assim por diante). O teste de que a separação está correta: adicionar uma nova etapa não deve exigir reescrever nada em `00-projeto/`.
