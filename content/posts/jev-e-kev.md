---
title: "Jev e Kev: modelos que decidem em vez de escrever"
slug: "jev-e-kev"
date: "2026-11-01"
excerpt: "O Jev, da TypeSafe, responde só sim ou não, uma opção de uma lista ou uma nota. Dois dias depois surgiu o Kev, uma alternativa aberta com a mesma API, que chega perto dos resultados na versão maior."
tags:
  - ia
  - arquitetura
published: true
---

**TL;DR;** O Jev, lançado pela TypeSafe AI em setembro de 2026, é um modelo que não gera texto: ele recebe um conteúdo e perguntas fechadas e devolve decisões com probabilidade. Segundo a empresa, é mais rápido e barato que um LLM para classificar, rotear e moderar. Dois dias depois apareceu o Kev, de Jared Palmer, uma família de modelos abertos que segue a mesma API. A versão maior do Kev fica a menos de um ponto do Jev em dados que nunca viu, e a menor roda num notebook, mas com resultados bem inferiores. A OpenAI respondeu duas semanas depois com uma API no mesmo formato. A ressalva é que quase todas as comparações foram publicadas pelos próprios autores.

### Um modelo que não escreve

Boa parte do uso de LLMs em produção não é conversa. É decidir: este e-mail é spam? Este chamado vai para qual equipe? Este comentário viola a política? Para isso, a gente costuma pedir ao modelo que responda em JSON, faz o parse e torce para o formato vir certo.

A TypeSafe AI, fundada por Diogo Almeida, que trabalhou na OpenAI, saiu do modo silencioso em 15 de setembro de 2026 com uma proposta diferente. O **Jev** não escreve a resposta. Você envia um texto e uma ou mais perguntas, e ele devolve um destes três tipos:

- **Sim ou não:** com a probabilidade de a resposta ser "sim".
- **Escolha:** a opção preferida de uma lista, com a probabilidade de cada opção.
- **Nota:** um valor de 0 a 10, calculado a partir das probabilidades de cada nível.

A empresa chama isso de modelo "System One", em referência ao pensamento rápido e intuitivo, em oposição ao raciocínio lento dos LLMs. Segundo a TypeSafe, o Jev é baseado em transformer, mas não é um LLM e não gera tokens um a um. Ele foi treinado para que as probabilidades sejam calibradas: se ele diz 90%, deve acertar perto de 90% das vezes. É isso que permite automatizar a decisão quando a confiança é alta e mandar para revisão humana quando não é.

Os números divulgados chamam atenção: acurácia parecida com a de GPT-5.6 e Claude Sonnet 5 nos conjuntos internos da empresa, custo de cerca de US$ 0,0007 por item (contra US$ 0,06 a 0,12 dos LLMs) e velocidade até 193 vezes maior. A própria TypeSafe diz que esse é o melhor caso, não o típico.

A adoção foi rápida. Segundo dados do gateway de IA da Vercel, duas semanas depois do lançamento o Jev já era usado por 35% das equipes pagantes de lá.

### O que ainda é fechado

O Jev está em acesso antecipado, por lista de espera. Os pesos não foram publicados, a arquitetura é descrita só em linhas gerais e, no lançamento, não havia avaliação independente. Quem quisesse rodar algo parecido dentro da própria infraestrutura não tinha como.

Isso durou pouco. Em 17 de setembro, dois dias depois do lançamento, Archer Hume publicou uma análise tentando reconstruir a arquitetura do Jev a partir do comportamento da API. No mesmo dia saiu a primeira versão do Kev, outro projeto com o mesmo objetivo.

### O Kev

O **Kev**, de Jared Palmer, é a alternativa que mais se parece com ele. É uma família de modelos com licença Apache 2.0, construída sobre os modelos abertos Qwen, em quatro tamanhos:

- **Kev-0.8B:** roda num notebook, numa GPU de 4 GB ou em qualquer Mac com Apple Silicon.
- **Kev-4B:** precisa de uma GPU L40S ou H100, ou de um Mac com 32 GB. É o ponto de partida recomendado.
- **Kev-9B:** precisa de uma GPU L40S ou H100.
- **Kev-27B:** precisa de uma GPU de 80 GB, como H100 ou B200.

Três escolhas tornam o projeto interessante:

- **A mesma API do Jev:** o servidor do Kev expõe o endpoint `/v1/systemone` no mesmo formato da TypeSafe. O SDK oficial funciona apontando para o servidor local, sem mudar o resto do código.
- **Sem cópia do Jev:** o README afirma que nenhuma resposta do Jev foi usada no treino. A semelhança está no formato e na arquitetura, não nos dados.
- **Treino barato:** nos tamanhos 0.8B, 4B e 9B, o checkpoint é um adaptador LoRA de rank 16 mais uma pequena "cabeça" de decisão sobre o modelo base. O Kev-27B ajusta todos os pesos. Um treino do Kev-4B custa cerca de US$ 1 numa H100.

Para mim, a parte mais elegante é a forma de ler a resposta. O texto e todas as perguntas entram numa única sequência de tokens. Uma máscara de atenção deixa cada pergunta enxergar o texto e a si mesma, mas não as outras perguntas, então o texto é processado uma vez só. No fim, a cabeça de decisão compara a representação de cada opção com a da pergunta, e um softmax transforma essas pontuações em probabilidades. Nenhum token de resposta é gerado.

Para testar localmente, o README sugere clonar o repositório e subir o servidor com o Kev-4B:

```bash
git clone https://github.com/jaredpalmer/kev.git && cd kev
uv sync --extra serve
uv run --extra serve python -m kev.serve --run jaredpalmer/kev-4b --port 8009
```

A partir daí, as requisições vão para `localhost:8009/v1/systemone`, com o texto em `state` e as perguntas em `questions`, cada uma com o seu tipo (`noul` para sim ou não, `choice` ou `score`) e as instruções.

### Quão perto ele chega

O README do Kev compara os modelos com o Jev em conjuntos de dados que o Kev nunca viu no treino. A acurácia de cada um foi:

- **Jev:** 0,857
- **Kev-27B:** 0,851
- **Kev-9B:** 0,820
- **Kev-4B:** 0,817
- **Kev-0.8B:** 0,648

O Kev-27B fica a menos de um ponto do Jev, e os modelos de 4B e 9B ficam a uns quatro pontos. O Kev-0.8B, o único que roda em qualquer notebook, fica bem atrás.

O próprio autor faz ressalvas importantes:

- **A comparação não é controlada:** não se sabe com que dados o Jev foi treinado.
- **Conhecimento geral pesa:** em perguntas que dependem do que o modelo sabe sobre o mundo, o Jev leva vantagem. No MMLU, um teste de conhecimento geral com perguntas de múltipla escolha, ele faz 0,90 contra 0,73 do Kev-9B, e o Kev-27B empata com ele. A folga aparece no MMLU-Pro, uma versão mais difícil: 0,840 do Jev contra 0,675 do Kev-27B. Essa diferença vem principalmente do modelo base.
- **O Kev-27B parte de um modelo Qwen já pós-treinado**, cujos dados de treino também não são conhecidos.

### O outro lado: o benchmark independente

Até agora, o único benchmark independente que encontrei é o classifier-benchmark, mantido no GitHub pelo usuário jabr. São 49 tarefas e 866 casos sintéticos, gerados e revisados por um comitê de sete LLMs. Nele, o Jev faz 0,966 de acurácia média, contra 0,720 do Von, 0,684 do GLiNER2 e 0,583 do Laya, todos abertos e bem menores.

O Kev não está nessa lista. Então, por enquanto, a afirmação de que ele chega perto do Jev depende das comparações publicadas pelo próprio projeto. Os outros projetos abertos que aparecem no benchmark mostram que a distância pode ser grande quando o modelo não foi ajustado para a tarefa.

**Atualização (28/11/2026):** depois da publicação deste post, o Pinggy atualizou o seu comparativo com o Decision Index 0.4.1, um ranking de modelos de decisão. Nele, o Kev faz 59,56 contra 60,24 do Jev, e alguns modelos abertos de 27B a 31B já passam o Jev, como o Karpo Decision 31B, com 73,86. Não consegui confirmar quem mantém esse ranking, então trate esses números com a mesma cautela.

Existem outras alternativas com propostas diferentes. O **Laya**, da Convai Innovations, tem 421M de parâmetros e responde em cerca de 40 ms por pergunta numa GPU T4 (em CPU, entre 190 e 460 ms), mas precisa de ajuste fino para ter bons resultados. O **SemIf** usa um Qwen de 4B sem nenhum treino e lê a resposta direto das probabilidades do modelo.

### E as grandes empresas?

A OpenAI respondeu rápido. No DevDay de 29 de setembro, duas semanas depois do Jev, ela anunciou a **Decisions API**, que a TechCrunch chegou a chamar de clone do Jev. A API entrou em beta pública em 6 de outubro e ficou disponível para todos em 22 de outubro.

O formato é praticamente o mesmo. Há três tipos de pergunta: `predicate`, que devolve a probabilidade de uma afirmação ser verdadeira, `choice` e `score`. As escolhas e notas vêm com a distribuição de probabilidades e um campo de confiança. As diferenças estão nos detalhes: ela aceita imagens e JSON além de texto, permite até 400 perguntas por requisição e roda sobre o GPT-6 Luna, um modelo geral. Segundo a OpenAI, ela é cerca de 10 vezes mais rápida do que fazer a mesma pergunta ao Luna pela API normal. A documentação não cita o Jev.

A Anthropic, até agora, não lançou nada parecido. O que ela lançou em 7 de outubro foi o **Claude Haiku 5.5**, um modelo geral pequeno, bem mais barato que o anterior e com ajuste de esforço, que a empresa posiciona para tarefas repetitivas e de alto volume, entre elas classificação. Ele continua gerando texto, sem um endpoint de decisão próprio. Minha leitura é que é uma aposta diferente: em vez de criar um modelo separado, deixar o modelo geral pequeno barato o bastante para esse tipo de tarefa.

### Vale a pena?

A ideia por trás do Jev é simples o bastante para ter sido reproduzida em dias: separar uma decisão da geração de texto, devolver probabilidades calibradas e cobrar pouco por isso. Minha leitura é que, com a OpenAI adotando o mesmo formato, isso deixou de ser só a aposta de uma startup. O que o Jev ainda tem de vantagem é a acurácia sem ajuste, especialmente quando a pergunta depende de conhecimento geral.

O Kev ganha em outros pontos. Os dados não saem da sua infraestrutura, não há lista de espera, o custo é o da sua própria GPU e dá para ajustar o modelo para o seu caso por poucos dólares. Como a API é a mesma, também dá para começar com o Jev e migrar depois, ou fazer o contrário, sem reescrever a integração.

Mas rodar na máquina pessoal não é o mesmo que estar pronto para produção. O Kev-0.8B, que roda num notebook, é ótimo para experimentar e entender a ideia, mas acerta 0,648 em dados novos. Os resultados próximos do Jev só aparecem no Kev-27B, que precisa de uma GPU de 80 GB. Para produção, a conta real é a de manter um modelo grande rodando, não a de um notebook.

Para quem já usa LLMs só para classificar coisas, os dois apontam na mesma direção: muita dessa decisão pode ir para um modelo menor e mais barato, desde que se meça a acurácia nos seus próprios dados antes.

### Referências

* **The Batch (DeepLearning.AI):** Jev, A Classification Model, Takes the Developer World By Storm, Spawns Imitators (25/09/2026). Disponível em: [https://www.deeplearning.ai/the-batch/models-built-to-do-one-thing-well](https://www.deeplearning.ai/the-batch/models-built-to-do-one-thing-well)
* **VKTR:** ChatGPT Co-Creator Launches TypeSafe AI With 'Jev,' a Model Built for Machines, Not People (16/09/2026). Disponível em: [https://www.vktr.com/ai-platforms/chatgpt-cocreator-launches-typesafe-ai-with-jev/](https://www.vktr.com/ai-platforms/chatgpt-cocreator-launches-typesafe-ai-with-jev/)
* **TechCrunch:** Jev is Vercel's fastest-adopted AI model ever (16/10/2026). Disponível em: [https://techcrunch.com/2026/10/16/jev-is-vercels-fastest-adopted-ai-model-ever/](https://techcrunch.com/2026/10/16/jev-is-vercels-fastest-adopted-ai-model-ever/)
* **TechCrunch:** OpenAI's Jev clone could help the frontier lab stop its swarming agents (30/09/2026). Disponível em: [https://techcrunch.com/2026/09/30/openais-jev-clone-could-help-the-frontier-lab-stop-its-swarming-agents/](https://techcrunch.com/2026/09/30/openais-jev-clone-could-help-the-frontier-lab-stop-its-swarming-agents/)
* **OpenAI Developer Community:** Decisions API is now available in Public Beta (06/10/2026). Disponível em: [https://community.openai.com/t/decisions-api-is-now-available-in-public-beta/1403877](https://community.openai.com/t/decisions-api-is-now-available-in-public-beta/1403877)
* **OpenAI:** Decisions (documentação). Disponível em: [https://developers.openai.com/api/docs/guides/decisions](https://developers.openai.com/api/docs/guides/decisions)
* **OpenAI:** Changelog da API. Disponível em: [https://developers.openai.com/api/docs/changelog](https://developers.openai.com/api/docs/changelog)
* **Anthropic:** Introducing Claude Haiku 5.5 (07/10/2026). Disponível em: [https://www.anthropic.com/claude-haiku-5-5](https://www.anthropic.com/claude-haiku-5-5)
* **Archer Hume:** Jev's Architecture Unmasked (17/09/2026). Disponível em: [https://archerhume.com/posts/jevs-architecture-unmasked](https://archerhume.com/posts/jevs-architecture-unmasked)
* **GitHub:** jaredpalmer/kev. Disponível em: [https://github.com/jaredpalmer/kev](https://github.com/jaredpalmer/kev)
* **GitHub:** jabr/classifier-benchmark. Disponível em: [https://github.com/jabr/classifier-benchmark](https://github.com/jabr/classifier-benchmark)
* **Hugging Face:** convaiinnovations/laya. Disponível em: [https://huggingface.co/convaiinnovations/laya](https://huggingface.co/convaiinnovations/laya)
* **Pinggy:** Best Open Source Jev Alternatives: 7 Self-Hosted Decision Models (23/09/2026, atualizado em 18/11/2026). Disponível em: [https://pinggy.io/blog/best_open_source_jev_alternatives_self_hosted_decision_models/](https://pinggy.io/blog/best_open_source_jev_alternatives_self_hosted_decision_models/)
