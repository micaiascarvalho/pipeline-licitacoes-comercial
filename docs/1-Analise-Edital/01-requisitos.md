# 01 — Requisitos da Etapa: Análise do Edital

Requisitos transversais em `../00-projeto/05-requisitos-nao-funcionais.md`. Aqui ficam os específicos desta etapa.

## Propósito

Transformar um edital já selecionado, com seus anexos, em um dossiê rastreável que permita ao analista **precificar** e **decidir participar**, em horas em vez de dois dias.

A etapa não redige peça, não protocola e não decide pelo analista. Produz o material sobre o qual ele decide.

## Natureza transacional

A etapa executa **MODO 1 e MODO 2 integralmente ou não executa**. Razão em `../00-projeto/03-modelo-de-etapas.md`: as dimensões do score vêm das duas subetapas, e o MODO 2 confronta o que o MODO 1 extraiu. Rodar metade entregaria números não conferidos com aparência de dados validados.

## Premissa de domínio

A Servfaz atua com **serviços continuados com dedicação de mão de obra**. Todo edital analisado é dessa natureza, e por isso os campos de mão de obra — jornada, CCT, insalubridade, férias, uniformes, EPI, conta vinculada — **sempre se aplicam** e sempre são respondidos. Quando o edital é silente, a resposta é `sem_previsao`, nunca ausência do campo.

---

## Requisitos funcionais

### RF-01 — Recepção por origem
Aceitar o lote por upload manual de pasta ou por download via API do PNCP a partir da identificação do certame. Qualquer origem produz lote idêntico, com SHA-256 por arquivo e origem carimbada. O upload manual cobre qualquer procedência, de modo que nenhuma fonte externa é pré-requisito para operar.

### RF-02 — Normalização com rastreabilidade de página
Converter PDF e DOCX em texto navegável, preservando tabelas e registrando **página impressa e página do PDF separadamente**. Páginas sem texto identificadas e encaminhadas para OCR. Extração degradada declarada no dossiê.

### RF-03 — Inventário documental com portão
Classificar os documentos recebidos e conferir a presença de edital, TR/PB, ETP, planilha estimativa, pesquisa de preços, minuta e retificações. Faltando peça relevante, **parar e devolver o relatório de cobertura**, perguntando se o usuário envia o faltante ou prossegue com lacuna declarada. Prosseguir é escolha legítima, registrada no dossiê.

### RF-04 — Índice de busca
Indexar o texto normalizado de modo a recuperar, para cada campo e cada eixo de análise, os trechos candidatos com seus localizadores.

### RF-05 — MODO 1: os 19 campos
Extrair os 19 campos de composição de preços especificados em `03-modo-1-composicao-precos.md`, cada um com valor, trecho literal, localizador, estado e confiança.

### RF-06 — Enumeração integral de listas
Uniformes, materiais e equipamentos, EPIs, postos de trabalho e benefícios são enumerados **item a item**, com quantidade e periodicidade quando o edital as fornece. É vedado condensar em "kit completo", "conjunto de uniformes" ou equivalente. Um item não enumerado é um item não precificado.

### RF-07 — Extrair, não descrever
O dado literal do edital é o valor: `R$ 1,00`, não "intervalo mínimo do sistema"; `CCT MTE nº DF000042/2025`, não "CCT do DF". Substituir dado existente por descrição genérica é defeito. Dado inexistente é `nao_localizado`.

### RF-08 — MODO 2: parecer estratégico
Produzir o parecer sobre os eixos de `04-modo-2-parecer-estrategico.md`, consumindo a saída estruturada do MODO 1 e o índice — sem reler o edital integralmente.

### RF-09 — Sinalização para a etapa jurídica
Identificar cláusulas candidatas a impugnação ou esclarecimento e entregá-las como **sinalizações**: trecho, localizador, efeito concreto e motivo da suspeita. Sem tese fundamentada, sem citação de súmula ou acórdão — fundamentar é trabalho da etapa jurídica.

### RF-10 — Contenção de fundamento jurídico
Não afirmar dispositivo legal, súmula ou acórdão cujo teor não esteja no material recebido. Referência não conferida recebe marca de *verificação externa pendente*. Número lembrado pelo modelo não equivale a texto legal verificado.

### RF-11 — Verificação mecânica antes da entrega
Conferir literalmente toda citação contra o texto-fonte; marcar referência jurídica sem lastro; varrer PII; conferir completude dos 19 campos; detectar peça redigida indevidamente. Item reprovado vira pendência declarada, não afirmação.

### RF-12 — Dossiê com cobertura declarada
Entregar documento que **abre pela cobertura e pelas lacunas** e fecha pela recomendação com score decomposto, na ordem: cobertura → cabeçalho do certame → MODO 1 → parecer → custos ocultos → sinalizações jurídicas → descartes → recomendação.

### RF-13 — Score explicável
Emitir recomendação de Go/No-Go com cada dimensão mostrando sua nota, seu estado e as evidências que a produziram. Dimensão não avaliada aparece como não avaliada, sem valor neutro. Modelo em `05-modelo-de-score.md`.

### RF-14 — Registro da decisão humana
Registrar a decisão do analista ao lado da recomendação emitida. É o par que permite calibrar o score ao longo do tempo.

### RF-15 — Proveniência
Gravar no dossiê o SHA das skills, a versão do prompt, a identificação do modelo e a versão do pipeline.

---

## Critérios de aceite

### Bloqueantes — reprovam a entrega

| # | Critério |
|---|---|
| CA-01 | Zero citações literais reprovadas na conferência contra o texto-fonte |
| CA-02 | Zero PII no dossiê entregue |
| CA-03 | Os 19 campos do MODO 1 presentes, cada um com estado explícito |
| CA-04 | Nenhum campo `extraido` sem trecho e sem localizador |
| CA-05 | Nenhuma afirmação de súmula, acórdão ou dispositivo sem teor no material |
| CA-06 | Nenhuma peça de impugnação redigida |
| CA-07 | Proveniência completa no dossiê |
| CA-08 | Lacunas declaradas quando houver documento ausente ou extração degradada |

### Mensuráveis — aferidos na validação

| # | Critério | Como mede |
|---|---|---|
| CA-09 | Recall sobre os achados do analista humano | Baseline retrospectivo |
| CA-10 | Concordância de recomendação entre execuções repetidas | Execução N vezes do mesmo certame |
| CA-11 | Tempo de ciclo por certame | Instrumentação por estágio |
| CA-12 | Taxa de campos `nao_localizado` que existiam no edital | Conferência manual no baseline |

Limiares numéricos em `06-plano-de-validacao.md`, fixados contra a base corrigida — não antes dela.

---

## Fora de escopo desta etapa

| O que | Onde fica |
|---|---|
| Escolher quais editais analisar | Analista |
| Fundamentar teses de impugnação | Etapa de Análise Jurídica |
| Redigir peça, assinar, protocolar | Fora da ferramenta |
| Montar a planilha de custos | Etapa própria; esta entrega os insumos |
| Cotar insumos | Etapa 4 do processo |
| Analisar concorrentes | Etapa própria, pós-sessão |
| Decidir participar | Analista |
