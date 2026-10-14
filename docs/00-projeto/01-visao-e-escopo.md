# 01 — Visão e Escopo

## O problema

A célula de licitações do Comercial analisa cada edital manualmente, com apoio do NotebookLM na versão gratuita. O diagnóstico levantado em reunião entre Comercial (Ana, Henrique) e TI/IA (Neemias e equipe) mediu **~2 dias por edital**, chegando a **2,5 dias** em editais grandes — o caso de referência tem 204 páginas.

É a maior alavanca isolada de tempo de todo o processo. De onze etapas mapeadas, a análise do edital é a que trava a cadeia inteira: o esclarecimento/impugnação depende dela, a composição de preços depende dela, e a decisão de participar ou não fica suspensa até que termine.

### O processo hoje, por etapa

| # | Etapa | Ferramenta atual | Tempo médio |
|---|---|---|---|
| 1 | Prospecção e triagem | ConLicitação + Excel | 2–3h |
| **2** | **Análise do edital** | **Leitura manual + NotebookLM free** | **~2 dias (até 2,5)** |
| 3 | Esclarecimento ou impugnação | ConLicitação, Dr. Licita | ~1 dia |
| 4 | Cotação de insumos | Conecta + Excel | ~3 dias |
| 5 | Planilha de custos e formação de preço | Excel | 4h a 3 dias |
| 8 | Acompanhamento e análise da concorrência | ConLicitação + manual | ~2h por concorrente (até 4h) |
| 10 | Habilitação | 100% manual | não medido |
| 11 | Elaboração de recurso | ConLicitação | ~1 dia (pode haver vários por certame) |

Cadastro de proposta, lance e proposta ajustada estão fora de escopo por decisão de risco: erro de precisão desclassifica a empresa.

### Dores específicas registradas

- **PDF degrada a extração.** Editais escaneados ou com muitas tabelas comprometem a leitura automática — daí a prioridade do pipeline PDF→Markdown.
- **A IA atual erra na extração.** O NotebookLM já colocou dois insumos numa mesma célula ao montar planilha.
- **Não há base única de preços de insumos.** Itens repetidos entre editais são recotados do zero.
- **A cronoanálise é medida por dia trabalhado, não por processo** — os números acima são estimativas a refazer.
- **Mediana de colocação da Servfaz em pregões: 14ª posição.** Há espaço competitivo a recuperar com análise mais rápida e mais precisa.

## A meta

Implantar automação inteligente na célula de licitações até **31/12/2026**, automatizando **55% dos processos operacionais repetitivos** e elevando em **40% a capacidade mensal de participação**. Em leitura operacional: reduzir de onze para seis os processos majoritariamente manuais.

O fluxo priorizado é **etapa 2 → 3 → 8 → 11**. Esta ferramenta ataca a etapa 2 primeiro, porque é a de maior ganho e porque as demais dependem do seu produto.

## Escopo

### O que esta ferramenta faz

Recebe **um edital já selecionado** e produz um dossiê de análise rastreável, com recomendação de Go/No-Go fundamentada.

### O que esta ferramenta não faz

**Não prospecta, não monitora e não sugere editais.** A decisão sobre *quais* editais analisar permanece com o analista, com as ferramentas de monitoramento que ele já usa. O pipeline começa depois dessa escolha.

Isso é delimitação de produto, não omissão. Monitoramento multi-fonte é commodity: as plataformas do setor entregam todas o mesmo pacote de boletim, filtro por perfil e alerta de prazo. Reconstruir isso gastaria esforço onde não há vantagem a conquistar.

### Onde está nossa vantagem

As plataformas de mercado entregam **resumo**. Nós precisamos de **parecer utilizável para precificar e impugnar** — o que exige três coisas que nenhuma delas oferece:

1. **Localizador conferido mecanicamente.** Toda afirmação aponta documento, item e página, e a citação é verificada contra o texto-fonte antes de entrar no dossiê.
2. **Matriz de descartes explícita.** O que foi considerado e rejeitado aparece, com o motivo. Um achado descartado com fundamento vale tanto quanto um achado confirmado — evita que o analista refaça o mesmo exame.
3. **Lacunas declaradas.** O dossiê diz o que *não* foi analisado e por quê, em vez de deixar o silêncio parecer cobertura.

A regra que sustenta as três: **ausência no material disponível não prova ausência no edital publicado.**

## Glossário

| Termo | Significado neste projeto |
|---|---|
| **Certame** | Um processo licitatório específico, identificado por órgão + modalidade + número + ano |
| **Lote de certame** | Conjunto de arquivos de um certame, normalizado e com hash, pronto para processar |
| **Etapa** | Unidade de avaliação opcional e transacional (análise do edital, análise jurídica, minuta…) |
| **Estágio** | Passo interno de uma etapa; não é opcional |
| **MODO 1** | Levantamento objetivo dos 19 campos para composição de preços |
| **MODO 2** | Parecer estratégico: habilitação, custos, riscos, vantagens competitivas |
| **Dossiê** | Documento final de uma etapa, entregue ao analista |
| **Localizador** | Referência no padrão `(Documento, item/cláusula, pág. X)` |
| **Lacuna** | Informação que não foi possível obter, declarada explicitamente no dossiê |
| **Achado** | Observação estruturada com trecho, localizador, efeito e classificação |
| **Descarte** | Achado candidato que foi examinado e rejeitado, com motivo registrado |
| **Skill** | Conjunto versionado de instruções de análise, produzido no repositório de skills |
| **HUB interno** | Proxy de modelos de linguagem da Servfaz, motor de inferência do pipeline |
| **CCT** | Convenção Coletiva de Trabalho, registrada no MTE — base dos custos de mão de obra |
| **PNCP** | Portal Nacional de Contratações Públicas, com API pública de consulta |

## Público

O usuário direto é o **analista de licitação do Comercial**. Ele decide o que analisar, recebe o dossiê, julga e assume a decisão. A ferramenta não decide por ele — reduz o tempo entre a chegada do edital e o momento em que ele tem material suficiente para decidir.
