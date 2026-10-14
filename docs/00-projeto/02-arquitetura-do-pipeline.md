# 02 — Arquitetura do Pipeline

Este documento descreve a arquitetura **comum a qualquer etapa**. O detalhamento de uma etapa específica fica na pasta da etapa.

## Princípio estruturante: o LLM só interpreta

A fronteira entre código e modelo de linguagem é a decisão arquitetural mais importante do projeto, porque é dela que decorre a rastreabilidade.

| Responsabilidade | Quem faz |
|---|---|
| Ler arquivos, extrair texto, paginar, calcular hash | **Código** |
| Localizar seções relevantes no documento | **Código** (índice de busca) |
| Interpretar o trecho, classificar, redigir | **LLM** |
| Conferir se a citação existe literalmente no texto-fonte | **Código** |
| Filtrar PII, montar o relatório, calcular o score | **Código** |
| Decidir participar do certame | **Humano** |

A razão é direta: um modelo que "lembra" de uma página ou parafraseia um trecho produz afirmação não verificável. Quando o localizador é atribuído pelo código que recortou o texto, e a citação é conferida por comparação literal depois, o erro de localização deixa de ser possível por construção — não por instrução no prompt.

O modelo nunca recebe a tarefa de "ler o edital e dizer o que acha". Recebe um recorte localizado e uma pergunta específica, e devolve estrutura.

## Estágios comuns

Cinco estágios se repetem em qualquer etapa. Os estágios de análise propriamente dita variam por etapa.

```
  COMUNS (preparação)                  ESPECÍFICOS          COMUNS (saída)
┌─────────────────────────────┐   ┌──────────────────┐   ┌──────────────────┐
│ 1. Recepção do lote         │   │                  │   │ 7. Verificação   │
│ 2. Normalização PDF→MD      │──►│  Análise da      │──►│    mecânica      │
│ 3. Inventário documental    │   │  etapa           │   │ 8. Entrega e     │
│ 4. Indexação e recorte      │   │                  │   │    decisão       │
└─────────────────────────────┘   └──────────────────┘   └──────────────────┘
         [código]                    [código + LLM]           [código + humano]
```

Os estágios 1–4 rodam **uma vez por certame** e são reaproveitados por todas as etapas. A segunda etapa não reextrai o edital: consome o lote normalizado e o índice que a primeira já produziu. Isso é o que torna as etapas subsequentes baratas.

### 1. Recepção do lote

Duas **opções de obtenção** à disposição do usuário, ambas desembocando no mesmo formato interno:

- **Upload manual de pasta** — caminho base, disponível desde o primeiro dia. Cobre qualquer procedência: arquivos baixados de onde o analista preferir chegam por aqui.
- **Download via API do PNCP** — o usuário informa o certame e o sistema baixa edital e anexos de `pncp.gov.br/api/consulta`. É conveniência de download, não prospecção.

Novas origens entram como adaptadores adicionais, sem efeito sobre os demais estágios — o lote produzido é o mesmo. Ver `08-questoes-abertas.md`.

Saída: lote com identificador estável do certame, origem carimbada e SHA-256 por arquivo.

### 2. Normalização

PDF e DOCX convertidos em Markdown com **marcador de página único e canônico**. A convenção precisa ser uma só — hoje o repositório de skills tem três formatos incompatíveis convivendo, o que é dívida a liquidar antes de implementar (ver `07-divida-tecnica-herdada.md`).

Requisitos da normalização:
- Tabelas preservadas, porque a maior parte dos dados de custo está em tabela.
- **Página impressa distinguida de página do PDF.** O analista cita a página impressa; o verificador precisa da página do PDF. Confundi-las inviabiliza a conferência.
- Páginas sem texto detectadas e encaminhadas para OCR.
- **Extração degradada é declarada, nunca silenciosa.** Um PDF escaneado que extrai mal precisa dizer isso, senão a ausência de um achado fica indistinguível da ausência do texto.

### 3. Inventário documental

Portão antes da análise. Confere a presença dos documentos que sustentam o cruzamento:

| Documento | Para que serve no cruzamento |
|---|---|
| Edital | Regras do certame — documento central |
| Termo de Referência / Projeto Básico | Especificação do objeto e dos postos |
| ETP | Motivação das exigências; é onde se checa se uma restrição tem estudo |
| Planilha de custos estimada | Base de exequibilidade |
| Pesquisa de preços / mapa de cotações | Confronto com o teto do edital |
| Minuta de contrato | Obrigações, penalidades, matriz de riscos |
| Retificações e avisos | Podem alterar qualquer um dos anteriores |

Faltando peça relevante, o pipeline **para e devolve o relatório de cobertura**, perguntando se o usuário envia o faltante ou prossegue com lacuna declarada. Prosseguir é escolha legítima e registrada — o que não é legítimo é analisar sem saber o que falta.

### 4. Indexação e recorte

Índice de busca sobre o texto normalizado, usado para localizar as seções que alimentam cada pergunta da etapa.

Serve aos dois requisitos em tensão: **tempo de ciclo**, porque o modelo processa trechos em vez do documento inteiro; e **rastreabilidade**, porque o localizador vem do recorte e não da memória do modelo.

Este índice é também o que viabiliza, mais tarde, a camada de pergunta livre sobre o edital — funcionalidade que as plataformas de mercado oferecem e que aqui sai praticamente de graça, por reuso.

### 7. Verificação mecânica

Portão de qualidade antes da entrega. Executa, sem LLM:

- **Conferência literal de citação** — todo trecho citado é procurado no texto-fonte. Não encontrado, não vira afirmação.
- **Lastro de referência jurídica** — dispositivo, súmula ou acórdão cujo teor não esteja no material recebe marca de *verificação externa pendente*. Número lembrado pelo modelo não é texto legal conferido.
- **Varredura de PII** — nomes e e-mails de pregoeiros e signatários aparecem nos editais e não podem propagar para a saída.
- **Completude de campos obrigatórios** da etapa.
- **Detecção de peça redigida indevidamente** — o pipeline analisa; não redige peça, não assina, não protocola.

Achado reprovado vira **pendência declarada**, não some. É aqui que "zero alucinação" deixa de ser intenção e vira mecanismo.

### 8. Entrega e decisão

Dossiê em Markdown exportável, aberto pela cobertura e pelas lacunas, fechado pela recomendação com score decomposto. O analista decide; o pipeline registra a decisão humana ao lado da recomendação — esse par é o que permite calibrar o score com o tempo.

## API-first

A primeira entrega é uma CLI, mas o desenho não pode assumir isso. O núcleo expõe operações sobre os contratos de dados; CLI e, depois, interface web são clientes dessas operações.

```
┌──────────┐  ┌──────────┐
│   CLI    │  │  Web/UI  │     ← clientes (fase seguinte)
└────┬─────┘  └────┬─────┘
     └─────┬───────┘
     ┌─────▼──────────────────────┐
     │  Núcleo do pipeline        │   ← estágios, contratos, registro
     └─────┬──────────────────────┘
     ┌─────▼──────┐  ┌────────────┐
     │ Adaptador  │  │ Adaptador  │   ← fronteiras substituíveis
     │  de LLM    │  │ de origem  │
     │ (HUB)      │  │ (PNCP…)    │
     └────────────┘  └────────────┘
```

Consequência prática: nenhuma regra de negócio mora na camada de interface, e nenhum estágio imprime diretamente na tela — produz dado, e o cliente apresenta.

## Adaptador de LLM

O motor é o **proxy / HUB interno** da Servfaz. A chamada fica isolada atrás de uma interface, por duas razões: trocar de modelo deve ser configuração, não refatoração; e toda troca precisa ser re-avaliável pelo mesmo harness, para que a mudança seja medida em vez de presumida.

O que o adaptador registra em cada chamada: identificação do modelo, versão do prompt, versão da skill, tokens consumidos, tempo.

## Estado e idempotência

O certame é a unidade de estado. Reprocessar o mesmo lote não deve refazer trabalho já feito: o hash de cada arquivo identifica o que mudou. Uma retificação publicada reprocessa o que ela afeta, não o edital inteiro.

O **registro de execução** por certame guarda quais etapas rodaram, quais foram dispensadas, quando e por decisão de quem — detalhado em `03-modelo-de-etapas.md`.
