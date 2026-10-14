# 08 — Questões Abertas

Decisões que dependem de informação ainda não disponível. Cada uma registra o que já se sabe, o que falta e qual o caminho sem a resposta — nenhuma delas bloqueia o desenho.

Itens já resolvidos permanecem aqui, marcados como tal, com a base da decisão e a condição que a reabriria. Decisão apagada é decisão que será retomada do zero daqui a seis meses.

---

## QA-01 — Integração programática com a plataforma de monitoramento — **descartada**

**Decisão.** Descartada como origem de arquivos. A plataforma de monitoramento hoje contratada não entra no desenho como fonte documentada nem como adaptador previsto.

**Base da decisão.** Verificação no site oficial — home, Ajuda, Banco de Dados e página do app — e em buscas abertas não encontrou API pública, webservice, integração com ERP ou exportação programática documentada. O produto se descreve por interface web, aplicativo e boletins diários por e-mail.

**Consequência prática.** Nenhuma. Os arquivos baixados pelo analista de qualquer plataforma chegam ao pipeline pelo upload manual, que é o caminho base e não pressupõe procedência. O estágio 1 nunca precisou saber de onde veio o PDF — só precisa do arquivo e do hash.

**Condição de reabertura.** Esta decisão se revisita apenas se surgir API disponível e contratada. Nesse caso, a mudança se resume a um adaptador adicional no estágio 1: o lote produzido é o mesmo, os contratos de dados não mudam, e nenhum outro estágio é afetado. É precisamente por o desenho não depender de fonte externa que o descarte sai barato — e que a reabertura também sairia.

**O que não fazer enquanto isso.** Não escrever requisito, contrato ou código antecipando a integração. Adaptador que não tem API para falar é especulação versionada.

---

## QA-02 — Busca lexical basta no estágio 4?

**Situação.** O repositório de skills já tem índice lexical funcionando, com BM25 sobre SQLite FTS5. Funciona bem quando o termo buscado aparece no texto — e em edital boa parte dos campos do MODO 1 usa vocabulário padronizado ("modo de disputa", "intervalo mínimo", "repactuação").

**O que falta.** Medir onde o lexical falha. A hipótese é que falhe quando o edital nomeia a coisa de outro jeito — "degrau de lances" em vez de "intervalo mínimo", ou uma exigência de habilitação descrita sem o termo técnico.

**Caminho sem a resposta.** Começar lexical, instrumentar a falha de recall por campo e decidir com dado. Uma camada semântica adicionada antes de haver evidência de necessidade adiciona custo e dependência sem ganho demonstrado.

**Critério de decisão.** Se a taxa de campos `nao_localizado` que o analista encontra manualmente no baseline retrospectivo se concentrar em falha de busca — e não em ausência real no edital —, a camada semântica se justifica.

---

## QA-03 — Quais as capacidades reais do HUB interno?

**Situação.** O motor definido é o proxy/HUB interno. O briefing registra que o GAIA já tem CCTs carregadas, o que é relevante: a validação de piso salarial e benefícios contra a CCT é hoje o ponto mais frágil do MODO 2, e a skill prevê uma ferramenta `Conhecimento Servfaz` exatamente para isso, marcada como indisponível.

**O que falta.**

| Pergunta | Por que importa |
|---|---|
| Quais modelos estão disponíveis? | Define o teto de qualidade e a estratégia de custo por estágio |
| Qual a janela de contexto? | Edital de 214 páginas; o recorte mitiga, mas o limite condiciona o tamanho do bloco |
| Há limite de requisições concorrentes? | O paralelismo entre campos do MODO 1 é alavanca central de tempo |
| Suporta saída estruturada? | Reduz erro de parsing entre estágios |
| As CCTs do GAIA são consultáveis pelo pipeline? | Fecharia a lacuna do `Conhecimento Servfaz` |
| Há registro de tokens e custo por chamada? | RNF-07 depende disso |

**Caminho sem a resposta.** O adaptador de LLM isola a chamada, então o desenho segue. O que a resposta condiciona é o dimensionamento — tamanho do bloco, grau de paralelismo, estratégia de custo.

**Responsável sugerido:** TI/IA.

---

## QA-04 — Qual o critério de elegibilidade, e onde ele vive?

**Situação.** O briefing propõe como critério inicial: editais de até R$ 2 milhões/ano, sem insumos, apenas mão de obra e apoio administrativo — o perfil de menor risco.

**O que falta.** Definir se esse critério é da **ferramenta** ou do **analista**. O escopo deste projeto exclui seleção de editais, o que sugere que o filtro pertence ao analista, na triagem que ele já faz. Mas há um uso legítimo dentro da ferramenta: avisar, após a extração do cabeçalho, que o certame está fora do perfil — informação, não bloqueio.

**Caminho sem a resposta.** Tratar como aviso informativo, nunca como recusa de processar. Recusar seria fazer seleção de editais pela porta dos fundos.

---

## QA-05 — Qual o alvo numérico de tempo de ciclo?

**Situação.** O tempo atual, ~2 dias, foi medido por dia trabalhado e não por processo individual. O próprio briefing registra a necessidade de refazer a cronoanálise, a cargo do setor de Processos.

**O que falta.** A cronoanálise refeita, para que o alvo seja comparável com a base.

**Caminho sem a resposta.** Instrumentar tempo por estágio desde o início e fixar a meta numérica durante o piloto, contra a base corrigida. Fixar agora produziria métrica decorativa — comparação entre duas medições incompatíveis.

---

## QA-06 — Onde ficam os dossiês e por quanto tempo?

**Situação.** Não discutido. Envolve volume de certames por mês, necessidade de histórico para auditoria e o perímetro de segurança do RNF-06.

**O que falta.** Volume esperado, política de retenção e quem além do analista precisa acessar dossiês antigos.

**Caminho sem a resposta.** Armazenamento local por certame na fase CLI, com a estrutura de diretórios já organizada por `certame_id` — o que torna a migração para armazenamento compartilhado uma cópia, não uma reescrita.
