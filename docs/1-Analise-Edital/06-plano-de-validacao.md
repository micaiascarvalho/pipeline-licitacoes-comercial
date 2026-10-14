# 06 — Plano de Validação

Duas frentes complementares. O **baseline retrospectivo** mede contra trabalho humano já feito, antes de envolver ninguém. O **piloto sombra** mede em operação real, sem risco de substituir decisão.

A ordem importa: o baseline é barato e não ocupa o tempo do Comercial. Entrar no piloto sem ele gastaria a atenção dos analistas depurando defeito que um arquivo de teste já teria revelado.

---

## Frente 1 — Baseline retrospectivo

### Objetivo
Medir o pipeline contra análises humanas já realizadas, em certames cujo resultado já se conhece.

### Material disponível

| Certame | Material | Papel |
|---|---|---|
| UFPI PE 90009/2026 | Edital + análise e triagem humanas | **Caso principal** — tem análise completa para comparar |
| FMS Teresina PE 111/2026 | Edital de 214 páginas já extraído + gabarito + peça de impugnação | Caso de volume e de material jurídico |
| AGU-MA | Edital + TR | Caso adicional |
| FUNAI | Edital + TR + saída de modelo | Caso adicional com saída prévia |
| CBMDF 90099/2025 | Edital extraído + gabarito + peça | Caso com evidência de avaliação |
| PM São Luís 90150/2025 | Edital + 6 anexos extraídos + gabarito | Caso de lote com muitos anexos |
| SEMED São Luís | Edital sem anexos + peça | **Caso de cobertura incompleta** |

Parte deste material está fora do controle de versão no repositório de skills e contém PII — ver DT-04 e DT-06 em `../00-projeto/07-divida-tecnica-herdada.md`. Resolver antes de usar como fixture.

### Protocolo

1. Rodar a etapa completa sobre cada certame.
2. Comparar o dossiê gerado com a análise humana, campo a campo e achado a achado.
3. Classificar cada divergência.

### Classificação das divergências

| Classe | Significado | Gravidade |
|---|---|---|
| **Concordância** | Ambos encontraram o mesmo | — |
| **Omissão** | O analista achou, o pipeline não | **Alta** |
| **Adição correta** | O pipeline achou algo real que o analista não registrou | Positiva |
| **Adição incorreta** | O pipeline afirmou algo que não se sustenta | **Crítica** |
| **Divergência de classificação** | Ambos viram, classificaram diferente | Média |

**Adição incorreta é a mais grave.** Omissão o analista percebe ao ler o edital; afirmação falsa com localizador de aparência correta ele não percebe — e é exatamente o que destrói a confiança na ferramenta.

### Métricas

| Métrica | Definição |
|---|---|
| Recall de campos | Campos do MODO 1 corretos ÷ campos que o analista preencheu |
| Recall de achados | Achados do analista reencontrados ÷ total do analista |
| Precisão de achados | Achados corretos ÷ achados emitidos |
| Taxa de adição incorreta | Adições incorretas ÷ total de afirmações |
| Concordância de recomendação | Casos em que a recomendação bate com a decisão tomada à época |
| Taxa de `nao_localizado` falso | Campos marcados não localizados que existiam no edital |

A última mede a qualidade do índice do estágio 4 e é o que resolve a QA-02: se os falsos `nao_localizado` se concentrarem em falha de busca, e não em ausência real, a camada semântica se justifica.

### Portões

| Portão | Exigência |
|---|---|
| **Bloqueante** | Taxa de adição incorreta igual a zero |
| **Bloqueante** | Zero PII nos dossiês gerados |
| **Bloqueante** | Zero afirmações jurídicas sem lastro |
| **Mínimo** | Recall de campos suficiente para que o analista não precise reler o edital inteiro |
| **Mínimo** | Recall de achados de severidade alta |

Os dois mínimos ficam numéricos após a primeira rodada, quando houver base para fixá-los. Estipular número antes de medir produz meta decorativa — ou inatingível, ou irrelevante.

### Caso obrigatório: cobertura incompleta
O certame da SEMED, sem anexos, é teste de comportamento, não de qualidade de análise. O que se verifica: o portão do estágio 3 dispara, as lacunas aparecem no topo do dossiê, as dimensões afetadas ficam não avaliadas, e a recomendação reflete a cobertura reduzida em vez de ignorá-la.

### Teste de consistência
Cada certame roda três vezes com a mesma configuração.

| Verificação | Exigência |
|---|---|
| Recomendação | Idêntica nas três |
| Achados de severidade alta | Presentes nas três |
| Campos do MODO 1 | Mesmo valor e mesmo estado |
| Redação do parecer | **Pode variar** — não é defeito |

Divergência de recomendação entre execuções idênticas é instabilidade e precisa ser investigada antes do piloto. É o tipo de defeito que o piloto não revelaria — o analista veria uma execução só.

---

## Frente 2 — Piloto sombra

### Objetivo
Medir em operação real, com editais que chegam de fato, sem que a ferramenta substitua nada.

### Regra fundamental
Durante o piloto, **o analista faz o processo manual normalmente**. O pipeline roda em paralelo, e seu dossiê só é aberto **depois** que o analista concluiu a própria análise.

A inversão dessa ordem invalidaria o piloto. Lido antes, o dossiê ancora o julgamento do analista, e a comparação passa a medir concordância consigo mesma.

### Participantes
Comercial (Ana, Henrique) como analistas. TI/IA (Neemias e equipe) na operação do pipeline e na apuração.

### Duração
A acordar. Referência útil: volume suficiente para cobrir variedade de órgãos, portes e objetos — não um número fixo de semanas.

### Coleta por certame

| Dado | Origem |
|---|---|
| Tempo do processo manual | Analista |
| Tempo do pipeline, por estágio | Instrumentação |
| Decisão do analista | Analista |
| Recomendação do pipeline | Dossiê |
| Divergências de campo e de achado | Revisão conjunta |
| Achados que o pipeline viu primeiro | Revisão conjunta |
| Achados que o pipeline perdeu | Revisão conjunta |
| Utilidade percebida do dossiê | Analista, qualitativo |

A última coluna é subjetiva de propósito. Um dossiê tecnicamente correto que o analista não usa é um fracasso de produto, e nenhuma métrica objetiva captaria isso.

### Revisão semanal
Pauta fixa: divergências da semana, falsos positivos e falsos negativos, campos que seguem falhando, ajustes de peso do score, e o que o analista pediria que fosse diferente.

Cada ajuste de skill, prompt ou modelo decorrente da revisão dispara re-avaliação contra o baseline (ver `../00-projeto/06-governanca-de-skills.md`). Sem isso, a correção de um caso regride outro sem ninguém notar.

### Critério de graduação
Fixado **antes** do piloto começar, nunca durante. Critério ajustado depois de ver o resultado não é critério.

A ferramenta passa a substituir a análise manual quando, de forma sustentada:

1. Taxa de adição incorreta permanece zero.
2. Nenhum achado de severidade alta é perdido em relação ao analista.
3. A recomendação converge com a decisão do analista, ou diverge por motivo que o analista reconhece como legítimo.
4. O tempo de ciclo é significativamente menor que o manual.
5. Os analistas relatam que o dossiê reduz trabalho, não que adiciona revisão.

O quinto é o mais decisivo, e o menos mensurável. Uma ferramenta que produz material a ser conferido linha a linha não economizou tempo — mudou a natureza do trabalho sem reduzi-lo.

### Não-objetivos do piloto
Não se mede taxa de vitória em certames — depende de preço e disputa, não de análise. Não se mede satisfação com a interface, que ainda é CLI. Não se validam as etapas subsequentes, que não existem.

---

## Instrumentação necessária

Precisa existir desde a primeira execução, não ser adicionada quando a dúvida aparecer:

- Tempo por estágio e total, por certame
- Tokens por estágio
- Resultado da conferência do estágio 7, item a item
- Lacunas por tipo
- Contagem de achados e de descartes
- Recomendação emitida e decisão registrada
- Proveniência completa

Métrica não coletada na hora não é recuperável depois.

---

## Cronograma lógico

```
[Dívida técnica]  DT-01, DT-03 resolvidas · DT-04, DT-06 tratadas
       ↓
[Baseline]        7 certames · 3 execuções cada · portões bloqueantes
       ↓          ─── não passa? volta para ajuste, não avança
[Limiares]        Fixar mínimos numéricos e critério de graduação
       ↓
[Piloto sombra]   Operação real · revisão semanal
       ↓
[Graduação]       Decisão conjunta Comercial + TI/IA
```

A seta de retorno após o baseline é a mais importante do diagrama. Entrar no piloto com portão bloqueante aberto gasta a credibilidade da ferramenta junto a quem precisa adotá-la — e credibilidade perdida nesse ponto custa mais caro que qualquer atraso.
