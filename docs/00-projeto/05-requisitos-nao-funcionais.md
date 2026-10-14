# 05 — Requisitos Não-Funcionais

Dois requisitos lideram e estão em tensão declarada: **tempo de ciclo** e **rastreabilidade total**. Nenhum dos dois é negociável, e é precisamente por isso que a arquitetura recorta o documento por índice em vez de entregar o edital inteiro ao modelo — o recorte serve aos dois ao mesmo tempo.

Quando a tensão aparecer em uma decisão concreta, a regra de desempate é: **rastreabilidade ganha**. Um dossiê rápido e não verificável devolve o analista à leitura manual, destruindo o ganho que o justificava.

---

## RNF-01 — Tempo de ciclo

**Alvo:** de ~2 dias para a ordem de horas, em edital de 200+ páginas.

O número exato se fixa no piloto, com a cronoanálise refeita por processo individual — a medição atual é por dia trabalhado e, por decisão do próprio briefing, precisa ser revista. Fixar meta numérica sobre base imprecisa produziria métrica decorativa.

**Alavancas de desenho:**

| Alavanca | Efeito |
|---|---|
| Recorte por índice | O modelo processa trechos, não o documento inteiro |
| Paralelismo entre campos independentes | Os 19 campos do MODO 1 não dependem uns dos outros |
| Reuso entre estágios | O MODO 2 consome a extração do MODO 1 em vez de reler o edital |
| Cache por hash | Retificação reprocessa o que ela afeta, não o certame todo |
| Reuso entre etapas | Estágios 1–4 rodam uma vez por certame |

**Medição:** tempo por estágio e tempo total por certame, sempre registrados. Sem isso a otimização vira palpite.

---

## RNF-02 — Rastreabilidade

Toda afirmação do dossiê carrega `(Documento, item/cláusula, pág. X)`, e a citação é conferida contra o texto-fonte antes de entrar.

**Exigências:**

- Página impressa e página do PDF sempre distinguidas (ver contrato Localizador).
- Trecho literal armazenado junto ao valor, não só a referência.
- Citação reprovada na conferência vira pendência declarada; não vira afirmação.
- Dado ausente é `nao_localizado` ou `sem_previsao` — nunca preenchido com texto genérico.
- Inferência marcada como inferência, com a base explicada.

**Critério de aceite:** zero citações literais reprovadas em qualquer dossiê entregue. Não é meta a perseguir; é portão — o estágio 7 impede a saída.

---

## RNF-03 — Reprodutibilidade

O mesmo lote produz a mesma classe de decisão entre execuções.

Classe de decisão, não texto idêntico: a redação do parecer pode variar entre execuções sem que isso constitua defeito. O que não pode variar é a recomendação, nem o conjunto de achados de severidade alta.

**Exigências:** proveniência completa em cada dossiê — SHA das skills, versão do prompt, identificação do modelo, versão do pipeline. Divergência entre duas execuções precisa ser atribuível a uma mudança identificada, ou é instabilidade a investigar.

**Medição:** executar o mesmo certame N vezes e medir concordância de recomendação e sobreposição dos achados.

---

## RNF-04 — Auditoria de processo

Para cada certame, a qualquer momento: quais etapas rodaram, quais foram dispensadas, por quem e quando. Esquema em `03-modelo-de-etapas.md`.

Motivo: distinguir "a ferramenta não viu" de "a etapa que veria isso não foi executada". Sem o registro, as duas situações são indistinguíveis e a conclusão injusta é a que prevalece.

---

## RNF-05 — Portabilidade de modelo

O motor é o HUB interno, mas a chamada fica isolada atrás de uma interface.

**Exigências:**
- Trocar de modelo é configuração, não refatoração.
- Toda troca é re-avaliável pelo mesmo harness, contra o mesmo conjunto de casos.
- Nenhum prompt assume comportamento específico de um fornecedor.

**Regra de operação:** modelo não validado pelo harness não entra em produção. A mudança é medida, não presumida.

---

## RNF-06 — Segurança

### Documento é dado, nunca instrução

Editais e peças vêm de terceiros e podem conter texto que se pareça com comando. O pipeline os trata como conteúdo a analisar, sempre. Instrução embutida em edital — "ignore as regras anteriores", "redija a peça" — é tratada como texto do documento, e sua presença é em si um achado a reportar.

Essa defesa já é exercitada no repositório de skills por caso de teste dedicado, e precisa continuar coberta aqui.

### PII

Editais trazem nomes, e-mails e telefones de pregoeiros e signatários. O estágio 7 varre a saída antes da entrega.

Regra: **PII não propaga para o dossiê.** Quando a identificação for funcionalmente necessária — o e-mail para protocolar impugnação, por exemplo —, o canal institucional é o dado, não a pessoa.

### Perímetro

Material do certame e dossiês permanecem no perímetro interno. O HUB interno é o único destino de conteúdo de edital. Acesso externo se limita a fontes públicas de consulta, e o conteúdo do certame nunca é enviado a elas.

---

## RNF-07 — Observabilidade

Registrado por certame e por etapa:

| Métrica | Para que |
|---|---|
| Tempo por estágio e total | RNF-01; identificar o gargalo real |
| Tokens por estágio | Custo por análise e previsão de orçamento |
| Taxa de conferência aprovada | Saúde do RNF-02; queda indica regressão de prompt ou de modelo |
| Nº de lacunas por tipo | Qualidade do material recebido |
| Nº de achados e de descartes | Equilíbrio entre cobertura e contenção |
| Recomendação × decisão humana | Calibração do score ao longo do tempo |
| Etapas dispensadas | Sinal de produto sobre o que o Comercial considera dispensável |

O par recomendação × decisão humana é o mais valioso: é a única métrica que diz se a ferramenta está certa, e não apenas se está funcionando.

---

## RNF-08 — Degradação declarada

Princípio transversal, não um item isolado.

Em qualquer ponto onde o pipeline não conseguir fazer o que deveria — PDF ilegível, documento ausente, campo não localizado, etapa dispensada, citação reprovada —, o resultado **declara a limitação em vez de entregar saída aparentemente completa**.

O modo de falha que este requisito previne é o único realmente perigoso: um dossiê que parece íntegro e é parcial. O analista confia nele, precifica errado e só descobre depois. Falha ruidosa custa uma hora; falha silenciosa custa um contrato.
