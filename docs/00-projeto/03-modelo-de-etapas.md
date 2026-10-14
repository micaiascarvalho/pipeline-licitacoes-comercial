# 03 — Modelo de Etapas

## Duas granularidades que não se confundem

O processo de licitação tem várias etapas de avaliação. Dentro de cada etapa há estágios. **A opcionalidade existe no nível da etapa; dentro dela não existe.**

```
CERTAME
│
├── Etapa 1 — Análise do Edital        ← opcional (analista escolhe)
│     ├── estágio: MODO 1              ← obrigatório se a etapa rodar
│     └── estágio: MODO 2              ← obrigatório se a etapa rodar
│
├── Etapa 2 — Análise Jurídica          ← opcional
├── Etapa 3 — Elaboração de Minuta      ← opcional
└── …                                   ← opcional
```

### Por que a etapa é uma transação

Uma etapa executa **integralmente ou não executa**. Não existe análise pela metade.

A razão é a integridade do produto. O score de Go/No-Go combina dimensões que vêm de subetapas diferentes: se o MODO 2 não rodou, o peso dos custos ocultos e o risco contratual simplesmente não têm valor — e um score calculado sobre as dimensões restantes mentiria por omissão, porque pareceria um score completo. O mesmo vale para a rastreabilidade: o MODO 2 cruza e valida dados que o MODO 1 extraiu; rodar só o primeiro entrega números não confrontados com aparência de dados conferidos.

Permitir "rodar só o MODO 1" pareceria economia e seria, na prática, a criação de um segundo produto — mais barato, menos confiável e indistinguível do primeiro no documento entregue. Se um levantamento rápido e isolado vier a ser necessário, ele deve ser uma **etapa própria**, com dossiê próprio e sem recomendação de Go/No-Go, não um modo degradado desta.

### Por que a etapa é opcional

O analista conhece o certame. Há casos em que uma análise jurídica não se justifica — edital simples, órgão conhecido, valor baixo, prazo apertado. Obrigar todas as etapas transformaria a ferramenta em burocracia e levaria ao abandono.

Mas a escolha é **registrada**. Pular uma etapa é uma decisão profissional legítima; decisão legítima é documentada, não invisível.

## Registro de execução

Cada certame carrega um registro que responde, a qualquer momento: o que rodou, o que foi dispensado, por quem e quando.

| Campo | Conteúdo |
|---|---|
| `etapa` | Identificador da etapa |
| `situacao` | `nao_iniciada` · `em_execucao` · `concluida` · `dispensada` · `falhou` |
| `decidido_por` | Analista responsável pela decisão de executar ou dispensar |
| `decidido_em` | Data e hora |
| `motivo_dispensa` | Texto livre, obrigatório quando `dispensada` |
| `versoes` | SHA das skills, versão do prompt, identificação do modelo |
| `dossie` | Referência ao documento produzido, quando houver |

Dois usos, ambos imediatos:

**Auditoria.** Seis meses depois, diante de um certame que correu mal, é possível distinguir "a ferramenta não viu" de "a etapa que veria isso não foi executada". Sem o registro, as duas situações são indistinguíveis — e a primeira conclusão, injusta, costuma ser a adotada.

**Calibração.** O padrão de dispensas mostra quais etapas o Comercial considera dispensáveis na prática. Se uma etapa é pulada quase sempre, ou ela não entrega valor ou está mal posicionada no fluxo. Isso é informação de produto, não ruído.

## Dependências entre etapas

Etapas não são livremente ordenáveis. Algumas consomem o produto de outras.

| Etapa | Depende de | Natureza da dependência |
|---|---|---|
| Análise do Edital | — | Só do lote normalizado e indexado |
| Análise Jurídica | Análise do Edital | **Forte** — consome os campos extraídos e as sinalizações do MODO 2 |
| Elaboração de Minuta | Análise Jurídica | **Forte** — a peça decorre das teses |
| Análise da Concorrência | — | Independente; roda após a sessão |
| Elaboração de Recurso | Análise da Concorrência | **Forte** |

Regra: ao dispensar uma etapa, as que dependem dela ficam **indisponíveis**, e a ferramenta diz por quê em vez de falhar obscuramente. O analista pode voltar atrás e executar a dependência — o registro guarda as duas decisões, não sobrescreve a primeira.

## Efeito da dispensa no dossiê

Quando uma etapa é dispensada, o dossiê consolidado do certame:

1. **Abre declarando a cobertura reduzida** — quais etapas não rodaram, quando e por decisão de quem.
2. **Não finge completude.** As seções que dependeriam da etapa dispensada aparecem marcadas como não avaliadas, nunca ausentes em silêncio.
3. **Não estima o que não foi analisado.** Dimensão sem avaliação não recebe valor neutro nem média — aparece como não avaliada, e a recomendação diz sobre o que foi construída.

É o mesmo princípio que governa as lacunas documentais: **ausência de análise não é evidência de ausência de problema.**

## Estado atual do modelo

Neste MVP existe **uma etapa implementada** — Análise do Edital. O modelo de etapas, ainda assim, é construído desde já, pelo motivo mais prosaico: retrofitar opcionalidade, registro de dispensa e dependências em um pipeline que assumiu etapa única é retrabalho garantido, e as etapas seguintes já estão mapeadas no briefing.

O custo de construir agora é baixo — um registro e uma checagem de dependência. O custo de construir depois inclui migrar os certames já processados.
