# 05 — Modelo de Score: Go/No-Go

## O que o score é e o que não é

O score **organiza a decisão do analista**. Não a substitui.

Um número isolado seria inútil aqui — o analista não precisa saber que o edital tirou 6,4; precisa saber *onde* ele tirou 6,4 e *por quê*. Por isso a recomendação é sempre apresentada decomposta, com cada dimensão mostrando sua nota, seu estado e as evidências que a produziram.

**Regra inegociável:** nenhuma recomendação sem decomposição visível.

## Recomendações possíveis

| Valor | Significado |
|---|---|
| `go` | Nenhuma dimensão impeditiva; riscos conhecidos e precificáveis |
| `go_com_ressalva` | Viável, mas há providência a tomar ou risco a mitigar antes da proposta |
| `no_go` | Há dimensão impeditiva |
| `indeterminado` | Dimensões demais não avaliadas para recomendar |

`indeterminado` não é falha da ferramenta: é o resultado honesto quando o material não sustenta recomendação. Uma recomendação construída sobre vazio é pior que nenhuma, porque carrega a mesma aparência de fundamento.

---

## Dimensões

### D1 — Aptidão de habilitação
**Fonte:** eixo E2 do MODO 2.
**Mede:** se a empresa consegue se habilitar.

| Situação | Efeito |
|---|---|
| Tudo classe A | Nota máxima |
| Itens classe B | Reduz proporcionalmente ao prazo necessário versus prazo disponível |
| Qualquer item classe C | **Impeditiva** |

Dimensão com poder de veto. Não adianta margem excelente em certame do qual não se participa.

### D2 — Viabilidade de margem
**Fonte:** eixo E3.
**Mede:** se o preço fecha.

Considera piso da CCT contra o teto do edital, cobertura dos benefícios obrigatórios, compatibilidade do teto com a pesquisa de preços do órgão, e margem remanescente frente ao degrau de lance.

Fica **não avaliada** sem planilha estimativa ou sem acesso à CCT. É a dimensão mais frequentemente não avaliada hoje, pela indisponibilidade da base de CCTs.

### D3 — Peso dos custos ocultos
**Fonte:** eixo E6.
**Mede:** quanto do custo não está evidente no objeto.

Pondera custos certos integralmente e custos prováveis parcialmente. Custo oculto alto não impede participar — impede participar *sem precificá-lo*, que é o erro que esta dimensão existe para evitar.

### D4 — Risco contratual e operacional
**Fonte:** eixo E5.
**Mede:** exposição durante a execução.

Penalidades desproporcionais, glosas de IMR mal calibradas, prazo de mobilização incompatível, obrigações acessórias onerosas, condições de pagamento que comprometem o fluxo de caixa.

### D5 — Severidade jurídica
**Fonte:** eixo E7.
**Mede:** quanto do certame depende de impugnação para ser viável.

Nota alta aqui tem leitura dupla, e as duas importam: há oportunidade — impugnação procedente pode abrir o certame —, e há risco — se a impugnação não prosperar, as condições permanecem.

Esta dimensão **não decide sozinha**. Alimenta a decisão de acionar ou não a etapa jurídica, que é opcional.

### D6 — Densidade de lacunas
**Fonte:** cobertura.
**Mede:** quanto da análise se apoia em material incompleto.

É a dimensão que modula a confiança nas demais. Lacuna alta não significa certame ruim; significa que ainda não se sabe o suficiente para julgá-lo. Acima de um limiar, força `indeterminado`.

---

## Composição

### Vetos primeiro
Antes de qualquer cálculo, duas verificações:

1. **D1 com item classe C** → `no_go`, pela impossibilidade de habilitação.
2. **D6 acima do limiar de lacunas** → `indeterminado`, por falta de base.

Vetos são binários e não se compensam. Uma margem excelente não resolve uma exigência de habilitação impossível de atender — e permitir que compensasse produziria exatamente o tipo de recomendação que leva a perder tempo em certame inviável.

### Agregação depois
Não havendo veto, as dimensões avaliadas compõem a recomendação. Pesos relativos a serem fixados no piloto, não antes dele: o peso correto é o que faz a recomendação convergir com a decisão do analista experiente, e isso se descobre comparando, não estipulando.

Ponto de partida para o piloto: viabilidade de margem e peso dos custos ocultos acima de risco contratual e severidade jurídica, porque os dois primeiros determinam se o contrato dá lucro e os dois últimos determinam quanto ele pode custar a mais.

### Dimensão não avaliada
Nunca recebe valor neutro, nem média das demais, nem é excluída em silêncio.

Aparece como `nao_avaliada`, conta para a densidade de lacunas (D6) e é citada na justificativa da recomendação. Atribuir valor neutro a uma dimensão desconhecida é exatamente o tipo de suposição que o resto do desenho existe para impedir: faria "não sei" parecer "está tudo bem".

---

## Apresentação

```
RECOMENDAÇÃO: GO COM RESSALVA

  D1 Aptidão de habilitação      ████████░░  alta
     → 1 item classe B: CNDT a renovar (venc. em 12 dias)
       (Edital, item 8.4.2, pág. 31)

  D2 Viabilidade de margem       ──────────  NÃO AVALIADA
     → Planilha estimativa ausente do lote
     → CCT PI000099/2026 citada; base de CCTs indisponível

  D3 Peso dos custos ocultos     █████░░░░░  média
     → 7 custos certos, 2 prováveis. Destaque: substituto
       de férias (TR, item 6.2, pág. 18)

  D4 Risco contratual            ██████░░░░  média
  D5 Severidade jurídica         ███░░░░░░░  baixa
  D6 Densidade de lacunas        ████░░░░░░  média

  Construída sobre 5 de 6 dimensões.
  A viabilidade de margem não foi avaliada — ver Cobertura.
```

Cada dimensão mostra nota, estado e o que a produziu, com localizador. O analista pode discordar da nota indo direto à evidência — que é o único tipo de discordância produtiva.

---

## Calibração

O score começa com pesos arbitrados e **só vale depois de calibrado**.

O mecanismo é o par recomendação × decisão humana, registrado em todo dossiê (RF-14). Ao longo do piloto, a divergência entre os dois é o dado que ajusta pesos e limiares.

Três padrões a observar:

| Padrão | Leitura |
|---|---|
| Recomenda `go`, analista descarta | Dimensão de risco subvalorizada, ou falta dimensão |
| Recomenda `no_go`, analista participa | Veto rígido demais, ou dimensão mal medida |
| `indeterminado` com frequência alta | Limiar de lacunas apertado demais, ou problema real de material |

O terceiro padrão é o mais informativo: `indeterminado` recorrente geralmente aponta para a qualidade do material recebido, não para o modelo de score — e nesse caso a correção é no estágio 3, não aqui.

## Limites conhecidos

- **Não prevê o resultado do certame.** Mede adequação do edital à empresa, não probabilidade de vitória. A mediana histórica da Servfaz — 14ª posição — depende de preço e de disputa, não de análise.
- **Não substitui julgamento sobre contexto.** Relacionamento com o órgão, estratégia de ocupação de praça e capacidade operacional no período não estão no edital e não entram no score.
- **Depende da qualidade do material.** É a função da D6 tornar essa dependência visível em vez de deixá-la implícita.
