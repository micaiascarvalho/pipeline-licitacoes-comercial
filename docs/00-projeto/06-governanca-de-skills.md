# 06 — Governança de Skills

## O que é uma skill neste projeto

Um conjunto versionado de instruções de análise, produzido e avaliado no repositório `analise-editais-licitacoes-skill`. A skill define *o que examinar e com que rigor*; o pipeline define *como o exame é executado, verificado e entregue*.

Duas skills importam no desenho atual:

| Skill | Etapa que especifica | Estado |
|---|---|---|
| `analise-editais-licitacoes` | Análise do Edital (MODO 1 e MODO 2) | Madura como prompt; sem evals próprias |
| `impugnacao-editais-tcu` | Análise Jurídica (etapa futura) | Madura, com evals, gabaritos e harness A/B |

## Modelo de acoplamento: cópia versionada

As skills são **copiadas** para dentro deste repositório, e o SHA de cada uma é registrado em todo dossiê gerado.

Foi a opção escolhida sobre submodule e sobre pacote publicado, por uma razão específica deste domínio: **trocar de skill muda o produto.** Uma skill nova pode classificar achados de outro modo, extrair campos diferentes ou mudar o limiar de contenção. Se a atualização fosse automática, dossiês gerados em semanas diferentes seriam incomparáveis sem que ninguém percebesse — e a comparação entre eles é justamente o que alimenta a calibração do score e o piloto sombra.

A cópia torna a atualização um ato deliberado, com data, autor e re-avaliação associadas.

### Onde ficam

As skills copiadas vivem em um diretório próprio deste repositório, cada uma com um arquivo de procedência registrando origem, SHA, data da cópia e quem copiou. O diretório é lido pelo pipeline e não é editado aqui: **correção de skill se faz no repositório de skills.** Editar a cópia produziria uma divergência silenciosa entre o que foi avaliado e o que roda — exatamente o problema que já existe hoje entre `skills/` e `.agents/` no repositório de origem, e que está registrado como dívida.

## Procedimento de atualização

1. A skill é alterada e avaliada **no repositório de skills**, contra seus casos.
2. A nova versão é copiada para cá, com SHA e data.
3. O pipeline é re-avaliado contra o conjunto de referência (ver `1-Analise-Edital/06-plano-de-validacao.md`).
4. Comparam-se os resultados com os da versão anterior, sobre os **mesmos** certames.
5. Sem regressão, a versão passa a valer. Com regressão, ou a skill volta, ou a regressão é aceita explicitamente e registrada.

O passo 4 é o que justifica todo o resto. Sem comparação sobre os mesmos certames, "melhorou" é opinião.

## Gatilho de re-avaliação

Re-avaliar é obrigatório quando mudar qualquer um dos três:

- **a skill** — instruções de análise;
- **o prompt do pipeline** — como a skill é aplicada a um recorte;
- **o modelo** — o que o HUB interno serve.

Os três produzem o mesmo efeito observável: saída diferente para a mesma entrada. Tratá-los sob a mesma regra evita a armadilha de versionar a skill com cuidado e trocar o modelo sem aviso.

## Proveniência no dossiê

Todo dossiê carrega SHA das skills usadas, versão do prompt, identificação do modelo e versão do pipeline (contrato em `04-contratos-de-dados.md`).

Isso responde, meses depois, a pergunta que sempre aparece quando dois dossiês divergem: *o que mudou entre eles?* Sem proveniência, a resposta honesta é "não sei", e a investigação começa do zero.

## Divisão de responsabilidade

| Pertence ao repositório de skills | Pertence a este repositório |
|---|---|
| O que examinar e com que rigor | Como o exame é executado e verificado |
| Taxonomia de classificação dos achados | Como o achado é armazenado e exibido |
| Regras de contenção e anti-alucinação | Os mecanismos que as tornam verificáveis |
| Evals e gabaritos de qualidade de análise | Métricas de produto: tempo, custo, adoção |

Quando surgir dúvida sobre onde um comportamento mora, o teste é: *isso mudaria se trocássemos de ferramenta, mantendo o método de análise?* Se sim, é do pipeline. Se não, é da skill.
