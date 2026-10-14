# 07 — Dívida Técnica Herdada

Pendências que vivem no repositório `analise-editais-licitacoes-skill` e que condicionam a implementação desta ferramenta. Não são defeitos de quem construiu: são o resíduo natural de um trabalho que evoluiu por exploração, de prompt de extração em setembro para método com evals e harness em outubro. O que muda agora é que parte desse resíduo vira dependência de produto.

Cada item traz o que é, por que importa aqui e qual o critério de pronto. **Nada aqui é corrigido neste repositório** — a correção é lá; aqui fica o registro do que precisa estar resolvido antes de implementar.

Estado verificado em 13/10/2026.

---

## DT-01 — Três convenções de marcador de página — **bloqueante**

**O que é.** O mesmo conceito, paginação do texto extraído, aparece em três formatos incompatíveis:

| Formato | Onde |
|---|---|
| `<!-- page N of 214 -->` | `edital-pe-111-2026-texto-extraido.md` |
| `<<<PAGINA_PDF n>>>` | textos do workspace de avaliação |
| `===== PÁGINA N DO PDF =====` | `output/extracao/` |

**Por que importa.** O localizador é o átomo da rastreabilidade, e a conferência literal do estágio 7 depende de resolver trecho → página de forma determinística. Três gramáticas significam três parsers, e um texto antigo processado pelo parser errado produz localizador errado com aparência de correto — o pior modo de falha possível, porque passa na conferência.

**Critério de pronto.** Uma convenção canônica definida, capaz de carregar **página impressa e página do PDF separadamente**, e todos os textos extraídos regerados nela.

---

## DT-02 — Duas cópias divergentes da skill de impugnação — **bloqueante para a etapa jurídica**

**O que é.** `skills/impugnacao-editais-tcu/SKILL.md` tem 103 linhas; `.agents/skills/impugnacao-editais-tcu/SKILL.md` tem 70 — a cópia em `.agents/` não recebeu o bloco de verificação documental prévia, adicionado no commit mais recente. Os scripts das duas cópias são idênticos; o que divergiu foi a instrução de análise. Parte dos artefatos de avaliação usa o caminho `.agents/` como canônico.

**Por que importa.** É exatamente a falha que a governança de skills deste projeto existe para prevenir: rodar uma versão e ter avaliado outra. Enquanto houver duas cópias sem fonte única declarada, o SHA registrado no dossiê não garante o que diz.

**Critério de pronto.** Uma fonte única declarada; a outra removida ou transformada em referência explícita. Scripts de avaliação apontando para a fonte única.

---

## DT-03 — Engine de extração em três lugares

**O que é.** A mesma lógica de extração e indexação existe em `skills/impugnacao-editais-tcu/scripts/pipeline.py`, em `.agents/skills/.../pipeline.py` (byte a byte idêntico hoje) e, reempacotada, em `skills/openwebui-impugnacao-editais-tcu/tools/impugnacao_tcu.py`, com 427 linhas.

**Por que importa.** As duas primeiras cópias são idênticas *hoje* — a divergência da DT-02 mostra o que acontece com cópias que ninguém reconcilia. Esta ferramenta reaproveita essa engine nos estágios 2 e 4; precisa saber qual é a dela.

**Critério de pronto.** Um lugar canônico para a lógica de extração e indexação. A variante Open WebUI pode continuar existindo como empacotamento, desde que consuma a mesma lógica em vez de reimplementá-la.

---

## DT-04 — Material de avaliação fora do controle de versão

**O que é.** Estão como não rastreados: `.agents/`, `briefing/`, `output/`, `skills/impugnacao-editais-tcu-workspace/` e `skills/impugnacao-editais-tcu/evals/evals.json`. Há ainda três pacotes comprimidos na raiz — `exec_pack.tgz` (7,9 MB), `grade_pack.tgz` (2,0 MB), `evid_pack.tgz` (10 KB) — sem procedência declarada, e cinco arquivos `.pyc` rastreados pelo git.

**Por que importa.** O workspace de avaliação contém gabaritos, transcripts e resultados A/B — a evidência de que a skill funciona. É o insumo direto do baseline retrospectivo descrito no plano de validação. Evidência que vive só em um disco não sobrevive a uma troca de máquina, e o resultado já medido teria de ser remedido.

**Critério de pronto.** Decisão explícita, item a item, entre versionar, arquivar fora do repositório com procedência declarada, ou descartar. Os `.tgz` identificados ou removidos. Os `.pyc` fora do índice.

---

## DT-05 — Duas gerações de skill convivendo

**O que é.** Na raiz, a geração de setembro: `SKILL.md`, `SKILL_triagem.md`, `licitacoes_estrutura.md` e os dois prompts de origem, em estilo prompt. Em `skills/`, a geração de outubro: método, taxonomia, evals, gabaritos e harness de ativação.

A primeira especifica a etapa que esta ferramenta implementa primeiro. A segunda é a única que tem avaliação com evidência.

**Por que importa.** A Análise do Edital é a primeira etapa a ser construída, e sua especificação é a geração **sem** evals. Há método maduro de avaliação no repositório, aplicado à skill da outra etapa.

**Critério de pronto.** Decidir se a skill de análise será elevada ao padrão da de impugnação — com casos, gabarito e rubrica — antes ou depois do piloto. Não é pré-requisito absoluto: o baseline retrospectivo contra as análises humanas de `Outputs/` cobre parte da necessidade. Mas é a diferença entre medir a etapa e confiar nela.

---

## DT-06 — PII no material de trabalho

**O que é.** Textos extraídos na raiz, no corpus de avaliação e nos insumos contêm nomes e e-mails de pregoeiros e signatários. Existe `anonimizar_pecas.py`, que trata as peças de impugnação, e o harness já considera PII nas checagens — mas o material da raiz não passou por isso.

**Por que importa.** Esses arquivos são a base de teste desta ferramenta. Se forem usados como fixture, o teste roda sobre dado pessoal real, e o RNF-06 passa a ser violado justamente no caminho que deveria verificá-lo.

**Critério de pronto.** Material usado como fixture anonimizado, ou classificado e mantido fora de qualquer artefato compartilhável. A varredura do estágio 7 cobre a saída; não cobre a entrada.

---

## Ordem sugerida

| Prioridade | Itens | Razão |
|---|---|---|
| Antes de implementar | DT-01, DT-03 | O pipeline depende diretamente dos dois |
| Antes do piloto | DT-04, DT-06 | O piloto precisa da evidência versionada e do material limpo |
| Antes da etapa jurídica | DT-02 | É a skill daquela etapa |
| Decisão consciente | DT-05 | Pode ser aceita e revisitada, desde que explicitamente |
