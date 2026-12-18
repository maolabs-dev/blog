---
title: "Nvidia e Google apertam a disputa com o Jev"
slug: "concorrentes-do-jev"
date: "2026-12-17"
excerpt: "Na mesma semana, a Nvidia lançou seu primeiro modelo de decisão, aberto, e o Google lançou a segunda versão do seu. A TypeSafe, criadora do Jev, respondeu prometendo estabilidade, não benchmark."
tags:
  - ia
  - arquitetura
published: true
---

**TL;DR;** Em 15 de dezembro de 2026, a Nvidia lançou o Nemotron 3.5 Decision, seu primeiro modelo de decisão, com pesos abertos e 8B de parâmetros. No mesmo dia, o Google lançou o Gemini Decision 2, acessível só por API, que passou o Jev no ranking de modelos de decisão da Artificial Analysis. No dia seguinte, a TypeSafe lançou o Jev 1.16 sem nenhum benchmark: a novidade é a garantia de que o modelo fica no ar por pelo menos dois anos. Minha leitura é que, perdendo a liderança em acurácia, a TypeSafe passou a competir em estabilidade, e que isso faz sentido para quem calibra os próprios limites de confiança.

### O contexto

Em novembro escrevi sobre o [Jev e o Kev](/posts/jev-e-kev): modelos que não geram texto, só recebem um conteúdo e perguntas fechadas e devolvem decisões com probabilidade. O Jev, da TypeSafe, foi lançado em setembro. O Kev, de Jared Palmer, é uma alternativa aberta que copiou o formato da API do Jev dois dias depois. Na época, a OpenAI também já tinha lançado a Decisions API no mesmo formato.

Desde então a lista cresceu. Segundo a TechCrunch, Amazon, Microsoft, Cloudflare e Perplexity já têm modelos de decisão. A mesma reportagem diz que esses modelos, principalmente o Jev, responderam por um quarto de todas as requisições do gateway de IA da Vercel em novembro.

### Nvidia: Nemotron 3.5 Decision

É o primeiro modelo de decisão da Nvidia, e o ponto principal é ter os pesos abertos:

* **Tamanho:** 8B de parâmetros, com pesos no Hugging Face em duas versões: NVFP4, comprimida e recomendada para as GPUs mais novas da Nvidia, e BF16, a versão sem compressão.
* **Licença:** OpenMDW 1.1, que permite uso comercial.
* **Velocidade:** segundo a Nvidia, a latência mediana é de cerca de 18 ms por decisão numa RTX PRO 6000, rodando o modelo direto na GPU.
* **Acurácia:** o model card informa 66 no Decision Index da Artificial Analysis, um ranking de modelos de decisão.
* **API:** o model card cita o endpoint `/v1/systemone`, o mesmo caminho da API do Jev que o Kev já tinha copiado.

O post de lançamento lista empresas que já usam o modelo, como CrowdStrike, Docusign, SAP e ServiceNow. Os casos citados são dois: checar a segurança antes de um agente agir e mandar as decisões de baixa confiança para um modelo maior ou para uma pessoa.

### Google: Gemini Decision 2

O Google foi pelo caminho oposto: acesso só por API, que a TechCrunch descreve como um modelo fechado, e foco em acurácia.

* **Acurácia:** segundo o Google, ele empata no primeiro lugar do Decision Index da Artificial Analysis, com 79 pontos. O Gemini Decision 1 tinha 66.
* **Velocidade:** segundo o Google, a latência é de 120 a 170 ms por chamada, contando a ida e a volta pela API. Não dá para comparar direto com os 18 ms da Nvidia, que não incluem a rede.
* **Preço:** US$ 0,10 por milhão de tokens de entrada, sem cobrança pela saída.
* **Entrada:** texto, imagem, áudio, vídeo e PDF, com até 256 mil tokens por requisição.
* **Onde usar:** no Google AI Studio e em prévia pública no Gemini para empresas.

Na tabela que acompanha o anúncio, o Jev 1.14, versão anterior ao lançamento desta semana, aparece com 66 no mesmo ranking. É a mesma nota do Nemotron e do Gemini Decision 1.

### A resposta da TypeSafe

No dia 16, a TypeSafe lançou o Jev 1.16. O post de lançamento avisa logo no começo que não tem benchmark nem demonstração. A empresa diz que o modelo melhora quase todos os casos de uso, mas não publica números. A novidade é o que ela chama de LTSafe, um suporte de longo prazo:

* **Aviso prévio:** 12 meses antes de qualquer modelo LTSafe ser desativado.
* **Vida garantida:** 24 meses para o Jev 1.16.
* **Desconto:** 50% no preço até 31 de dezembro de 2026.

A justificativa da empresa é que, ao usar um modelo por API, as dependências podem quebrar sem aviso, e que o costume de desativar LLMs é estranho para software de produção.

### E em português?

Para os modelos desta semana, ainda não existe número de acurácia só em português do Brasil, nem dos fabricantes, nem de avaliações independentes. O mais perto é a mesma tabela do Google, que traz o Global-MMLU-Lite, um teste de conhecimento geral em vários idiomas, com o português entre eles. Na média dos idiomas que não são o inglês, o Gemini Decision 2 acerta 89,4%, o Gemini Decision 1 acerta 86,0% e o Jev 1.14 acerta 85,0%. É uma média, não um resultado só do português. A Nvidia diz apenas que o modelo foi treinado com texto em inglês e em outros idiomas, sem citar o português nem dar números. A TypeSafe disse que o Jev 1.14 melhorou o suporte a vários idiomas, também sem números.

Para os modelos anteriores, existem testes independentes. Em outubro, o Fabio Akita comparou 23 modelos de decisão com casos em inglês e em português do Brasil, metade em cada idioma. Nos 84 casos em português, o Jev acertou 97,6%, o mesmo que em inglês. O Microsoft Decision-1 e o Perplexity Decider acertaram 100%. Alguns modelos abertos perderam bastante na tradução: o Kev 9B caiu de 92,9% em inglês para 83,3% em português. O próprio Akita avisa que o teste é sintético e pequeno, com casos escritos com ajuda de IA. Ele também recalculou o único teste anterior do Jev em português que encontrou, com as questões do ENEM 2025: o Jev acertou 103 questões, contra 102 de um modelo aberto de 120B, um empate estatístico. E um estudo brasileiro publicado no arXiv usou o Jev para julgar a relevância de documentos em português, com concordância exata de 53% a 65% com os julgamentos de referência.

Nenhum desses testes inclui o Nemotron ou o Gemini Decision 2. Para quem vai classificar textos em português com eles, a única medida confiável por enquanto é a que você fizer com os seus próprios dados. Foi o que eu fiz em seguida: rodei esses modelos em duas provas de concurso do Cebraspe, e os resultados estão [neste post](/posts/modelos-de-decisao-provas-cebraspe).

### Minha leitura

Em setembro, a dúvida era se alguém conseguiria copiar o Jev. Hoje a dúvida é por que escolher o Jev entre tantas opções. A categoria se firmou: a Nvidia adotou o mesmo caminho de API, e o Google passou à frente no ranking.

Com o Jev 1.14 empatado no fim da tabela do Google, faz sentido a TypeSafe competir em outra coisa. E acho que ela escolheu um ponto real. Quem usa um modelo de decisão em produção escolhe um limite de confiança: acima de 90%, por exemplo, a decisão é automática, e abaixo vai para revisão humana. Esse limite tem que sair de uma amostra rotulada com os seus próprios dados, não de um benchmark, porque o que importa é quantos casos vão parar na mão de uma pessoa. Quando o modelo muda de versão, as probabilidades mudam e a calibração precisa ser refeita. Saber que o modelo fica dois anos sem mudar vale mais para muita gente do que alguns pontos no ranking.

Antes de escolher qualquer um deles, vale um teste simples: dá para escrever todas as respostas possíveis antes de ver o documento? Se dá, é uma decisão, e um desses modelos resolve. Se não dá, é extração, e ainda precisa de um LLM.

A ressalva de sempre continua: os números de velocidade e de acurácia vêm das próprias empresas, e o ranking diz pouco sobre os seus dados. Vale medir no seu caso antes de trocar.

### Referências

* **TechCrunch:** Nvidia is latest to challenge Jev with its first open weight decision model (15/12/2026). Disponível em: [https://techcrunch.com/2026/12/15/nvidia-is-latest-to-challenge-jev-with-its-first-open-weight-decision-model/](https://techcrunch.com/2026/12/15/nvidia-is-latest-to-challenge-jev-with-its-first-open-weight-decision-model/)
* **NVIDIA Technical Blog:** NVIDIA Nemotron 3.5 Decision Brings Fast, Accurate Decisions to AI Agents (15/12/2026). Disponível em: [https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/)
* **Hugging Face:** nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4 (15/12/2026). Disponível em: [https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4)
* **Google:** Gemini Decision 2: A frontier decision model (15/12/2026). Disponível em: [https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)
* **Fabio Akita:** Understanding the Jev Hype: What Is It For? (03/10/2026). Disponível em: [https://akitaonrails.com/en/2026/10/03/understanding-the-jev-hype-what-is-it-for/](https://akitaonrails.com/en/2026/10/03/understanding-the-jev-hype-what-is-it-for/)
* **Fabio Akita:** Qual modelo de decisão/classificador de IA tipo Jev é melhor? (10/10/2026). Disponível em: [https://akitaonrails.com/2026/10/10/qual-modelo-de-decisao-classificador-de-ia-tipo-jev-e-melhor/](https://akitaonrails.com/2026/10/10/qual-modelo-de-decisao-classificador-de-ia-tipo-jev-e-melhor/)
* **arXiv:** Jev-as-a-Judge for Brazilian Portuguese Information Retrieval: Relevance Assessment and Reranking (16/10/2026). Disponível em: [https://arxiv.org/abs/2610.23346](https://arxiv.org/abs/2610.23346)
* **Hugging Face:** CohereLabs/Global-MMLU-Lite. Disponível em: [https://huggingface.co/datasets/CohereLabs/Global-MMLU-Lite](https://huggingface.co/datasets/CohereLabs/Global-MMLU-Lite)
* **TypeSafe AI:** Changelog. Disponível em: [https://docs.typesafe.ai/changelog](https://docs.typesafe.ai/changelog)
* **TypeSafe AI:** Jev 1.16: One small step for model number, one giant leap for prod (16/12/2026). Disponível em: [https://typesafe.ai/blog/jev-1-16](https://typesafe.ai/blog/jev-1-16)
