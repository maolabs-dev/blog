---
title: "A pipeline e o viaduto"
slug: "pipeline-e-o-viaduto"
date: "2026-12-04"
excerpt: "Com a IA escrevendo mais código, a pipeline virou o gargalo. Acelerar uma etapa só empurra o engarrafamento para a próxima, e parte da conta vai para quem mantém os registros de pacotes."
tags:
  - devops
  - ci-cd
  - ia
published: true
---

**TL;DR;** Com a IA escrevendo mais código, a pipeline virou o gargalo. Uma saída que tenho visto é inverter a ordem: subir o código direto num ambiente e rodar os testes em paralelo. Minha leitura é que isso funciona como um viaduto no trânsito: resolve um cruzamento e o engarrafamento aparece mais à frente. Os dados do DORA e o que Google, Anthropic e OpenAI publicaram mostram o gargalo andando da escrita para a revisão, da revisão para o CI e do CI para a publicação. Tem também um custo fora da empresa: cada build baixa bibliotecas de registros públicos, mantidos por fundações que já pedem para a gente usar cache. Os próprios registros apontam CI e agentes de IA como parte do problema, embora ninguém meça quanto. A pergunta que falta é se precisa passar tanto carro.

### O viaduto

Quem mora em cidade grande conhece a cena. A prefeitura constrói um viaduto para acabar com o engarrafamento de um cruzamento. Por uns meses funciona. Depois o trânsito volta, por dois motivos. O primeiro é que a fila só mudou de lugar: os carros passam rápido pelo viaduto e param no próximo semáforo. O segundo é que a via mais rápida atrai mais carros. Na engenharia de tráfego, esse segundo efeito tem nome: demanda induzida.

Vejo os dois na pipeline. O time ganha velocidade para escrever código, a fila de pull requests cresce e a revisão vira o ponto lento. Aí alguém acelera a revisão, e a fila passa para os testes. Acelera os testes, e ela passa para o deploy, para a loja de apps, para o suporte. Esse é o primeiro efeito, e é o que os dados abaixo mostram. O segundo é a minha suspeita: com cada etapa mais rápida, a gente se sente à vontade para mandar ainda mais mudanças.

### Trocar a ordem

Uma direção que me chamou atenção é subir o código direto num ambiente para testar rápido, enquanto os testes rodam em paralelo. É uma versão do que se chama de *shift-right*: em vez de bloquear tudo antes, você valida mais perto da produção, com canary (liberar para uma fatia pequena de usuários) e feature flags (ligar e desligar a mudança sem novo deploy).

Para mim, isso só funciona com três condições:

* **Raio de impacto pequeno:** se der errado, poucos usuários veem o erro.
* **Rollback barato:** voltar atrás leva segundos, não uma reunião.
* **Observabilidade boa:** você descobre o erro pelos gráficos, não pelo usuário reclamando.

Sem isso, a troca de ordem não tira o engarrafamento. Ela só leva o engarrafamento para a produção, e quem testa passa a ser o usuário.

### O engarrafamento andou

O DORA, programa de pesquisa do Google sobre entrega de software, mediu isso em 2024. Cada aumento de 25% na adoção de IA estava associado a 1,5% a menos de throughput (quantas mudanças chegam à produção) e 7,2% a menos de estabilidade (quantas mudanças dão problema depois do deploy). Os autores concluíram que melhorar o desenvolvimento não melhora a entrega sem o básico: lotes pequenos e testes robustos.

Em 2025, a relação com o throughput virou positiva. Com a estabilidade, continuou negativa. O relatório diz que a IA não conserta um time: ela amplifica o que já existe.

As empresas que mais usam IA para programar dizem o mesmo, com as próprias palavras:

* **Google:** em abril de 2026, Sundar Pichai disse que 75% do código novo do Google é gerado por IA e aprovado por engenheiros. No mesmo mês, um texto do escritório do CTO do Google Cloud afirmou que o gargalo saiu da escrita do código e foi para a revisão e a integração.
* **Anthropic:** ao lançar o Code Review, uma ferramenta de revisão de código para o Claude Code, em março de 2026, a empresa escreveu que a revisão de código virou um gargalo. Em outubro, a InfoQ relatou um post da empresa: as mudanças mescladas no monorepo da Anthropic passaram de cerca de 2.500 por dia em maio para mais de 30.000 em setembro, e a revisão foi a próxima coisa a quebrar.
* **OpenAI:** em dezembro de 2025, a empresa escreveu que o volume de código gerado passa rápido do limite que humanos conseguem revisar com cuidado. Em setembro de 2026, Venkat, vice-presidente da OpenAI, contou à newsletter The Pragmatic Engineer que todas as partes da pipeline de build, teste e deploy estão sob muito mais carga, cerca de 10 vezes mais em alguns sistemas em uns seis meses. A publicação na App Store e no Google Play também virou gargalo.

Procurei o mesmo tipo de material da xAI, a empresa do Grok, e não achei nada sobre revisão, CI ou processo de engenharia.

Quase todos esses números vêm das próprias empresas, que vendem a solução. Não encontrei auditoria externa de nenhum deles.

### A resposta é mais viaduto

Nos três casos, a resposta vai na direção de mais automação:

* **OpenAI:** agentes revisando o código, cada um especialista num assunto, e um agente que aprova sozinho os PRs de baixo risco.
* **Anthropic:** o Code Review usa vários agentes em paralelo, mas não aprova PR. A empresa tem como meta que a maioria dos PRs entre no código com no máximo um humano no fluxo.
* **Google:** o time do escritório do CTO mantém a revisão humana, com a IA ajudando o revisor, e criou uma aprovação condicionada: o revisor aprova, e o PR só entra se os testes passarem.

Pode até funcionar. Mas é mais uma faixa no viaduto. A pergunta "precisa passar tanto carro?" quase não aparece.

Um dado da própria Anthropic ajuda a pensar. Numa pesquisa interna de dezembro de 2025, mais da metade dos engenheiros disse que consegue delegar por completo só de 0 a 20% do trabalho. Entre as tarefas que eles delegam, aparecem as fáceis de conferir. Minha leitura é que quem limita o quanto dá para delegar é a verificação, não a escrita.

### A estrada dos outros

O viaduto tem um custo que não aparece no trânsito de quem passa por ele. Cada execução de pipeline baixa dependências: pacotes do npm, do PyPI, do Maven Central, imagens do Docker Hub. Esses registros são públicos e, em boa parte, mantidos por fundações e doações.

Em setembro de 2025, os mantenedores do PyPI, do Maven Central, do crates.io, do Packagist, do Open VSX e outros assinaram uma declaração conjunta chamada "Open Infrastructure is Not Free". O texto diz que CI automatizado, scanners e builds efêmeros de contêiner baixam pacotes sem cache, sem limite e sem consciência da carga que geram, e que os agentes de IA aumentam esse uso. Uma continuação, de maio de 2026, prevê mais de 10 trilhões de downloads no ano, o que dá mais de 1 bilhão por hora.

Os números de cada registro mostram o tamanho:

* **Maven Central:** a Sonatype, que mantém o registro de bibliotecas Java, mediu que cerca de 1% dos IPs consome 83% da banda e que uns 75% do tráfego vem das grandes nuvens. Há organizações que baixam o mesmo componente mais de meio milhão de vezes por mês. Num caso citado pelo The Register, os 60 desenvolvedores de uma loja de departamentos geravam mais tráfego que todos os usuários de internet a cabo do mundo, porque os builds pulavam o Nexus, o repositório interno da empresa que guarda cópias dos pacotes. A Sonatype responde com bloqueios por excesso de uso, que podem durar até 30 dias.
* **PyPI:** em agosto de 2026, o registro de pacotes Python atendia mais de 6 bilhões de requisições e cerca de 10 PB de tráfego de saída por dia. O gasto na AWS em julho de 2026 foi cerca de 69% maior que em julho de 2025.
* **Open VSX:** é o registro de extensões de editores como o VS Code, usado por ferramentas como Cursor e Windsurf. Em fevereiro de 2026, a Eclipse, que mantém o registro, escreveu que um desenvolvedor usando agentes gera a carga de 20 ou mais usuários tradicionais. É uma estimativa, sem medição publicada.

Nenhuma das fontes que li separa quanto desse tráfego vem só de CI ou só de agentes. O diagnóstico, por enquanto, é qualitativo.

Em 2024, a Sonatype deu a um texto sobre isso o título "Maven Central and the Tragedy of the Commons": a tragédia dos comuns, quando cada um usa um recurso compartilhado como se fosse de graça, até ele esgotar.

### Conferi a minha pipeline

Antes de apontar o dedo, olhei a pipeline deste blog, que é feito em Laravel (PHP) e roda no GitHub Actions:

* **O que já está bom:** a pipeline filtra por caminho. Quando só muda um post, o job de testes nem roda. E o build da imagem usa o cache do GitHub Actions (`cache-from: type=gha`): se as dependências não mudaram, o Docker reaproveita a camada e não baixa tudo de novo.
* **O que não está:** quando o código muda, o job de testes roda `composer install` sem cache de dependências e baixa os pacotes do Packagist de novo.
* **O que eu não tinha percebido:** os posts ficam dentro da imagem. Este texto, ao ser publicado, vai gerar uma imagem nova e um deploy, para mudar um arquivo Markdown. O cache evita baixar as bibliotecas de novo, mas o build e o deploy rodam inteiros.

É pequeno, mas é o padrão de que os registros reclamam, multiplicado por milhões de repositórios.

### Minha leitura

Não acho que a solução seja parar de acelerar. A pipeline existe para proteger a produção, e ficar mais rápida é bom. Mas acho que vale fazer outras perguntas antes de construir mais um viaduto:

* **Precisa rodar?** Filtrar por caminho, rodar só os testes afetados, não reconstruir tudo para mudar um texto.
* **Precisa baixar?** Cache de dependências e um proxy local (como Nexus ou Artifactory) antes de pensar em runner mais rápido.
* **O lote está pequeno?** O DORA insiste nisso há anos. Mudanças pequenas são mais fáceis de revisar, testar e desfazer.
* **Dá para voltar atrás?** É a condição para trocar a ordem e testar perto da produção. Se o rollback não for barato, subir antes de testar só passa o risco para o usuário.

A busca pela hiperprodutividade trata o volume como métrica: mais PRs, mais deploys, mais linhas. No trânsito, a medida que importa não é quantos carros passam, é se as pessoas chegam aonde precisam ir. Na pipeline, é se a mudança chega ao usuário funcionando e se fica de pé depois.

### Referências

* **DORA:** Accelerate State of DevOps Report 2024 (22/10/2024). Disponível em: [https://services.google.com/fh/files/misc/2024_final_dora_report.pdf](https://services.google.com/fh/files/misc/2024_final_dora_report.pdf)
* **Google Cloud:** Announcing the 2024 DORA report (22/10/2024). Disponível em: [https://cloud.google.com/blog/products/devops-sre/announcing-the-2024-dora-report](https://cloud.google.com/blog/products/devops-sre/announcing-the-2024-dora-report)
* **Google Cloud:** Announcing the 2025 DORA report (23/09/2025). Disponível em: [https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report)
* **Google:** Sundar Pichai no Google Cloud Next '26 (22/04/2026). Disponível em: [https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/)
* **Google Cloud:** When AI writes the code, who reviews it? (28/04/2026). Disponível em: [https://cloud.google.com/transform/when-ai-writes-the-code-who-reviews-it-cto-google-cloud](https://cloud.google.com/transform/when-ai-writes-the-code-who-reviews-it-cto-google-cloud)
* **Claude:** Bringing Code Review to Claude Code (09/03/2026). Disponível em: [https://claude.com/resources/articles/code-review](https://claude.com/resources/articles/code-review)
* **InfoQ:** Anthropic Says Nobody Needs a Mental Model of Claude Code. Practitioners Are Testing That (29/10/2026). Disponível em: [https://www.infoq.com/news/2026/10/anthropic-code-review/](https://www.infoq.com/news/2026/10/anthropic-code-review/)
* **Anthropic:** How AI is transforming work at Anthropic (02/12/2025). Disponível em: [https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic)
* **OpenAI:** A Practical Approach to Verifying Code at Scale (01/12/2025). Disponível em: [https://openai.com/safety-alignment/scaling-code-verification/](https://openai.com/safety-alignment/scaling-code-verification/)
* **The Pragmatic Engineer:** Inside OpenAI's agentic software factory (15/09/2026). Disponível em: [https://newsletter.pragmaticengineer.com/p/openai-software-factory](https://newsletter.pragmaticengineer.com/p/openai-software-factory)
* **Eclipse Foundation:** Open Infrastructure is Not Free: A Joint Statement on Sustainable Stewardship (23/09/2025). Disponível em: [https://newsroom.eclipse.org/news/announcements/open-infrastructure-not-free-joint-statement-sustainable-stewardship](https://newsroom.eclipse.org/news/announcements/open-infrastructure-not-free-joint-statement-sustainable-stewardship)
* **OpenSSF:** Open Infrastructure is Not Free, Part II: The Hidden Cost of Running Package Registries (06/05/2026). Disponível em: [https://openssf.org/blog/2026/05/06/open-infrastructure-is-not-free-part-ii-the-hidden-cost-of-running-package-registries/](https://openssf.org/blog/2026/05/06/open-infrastructure-is-not-free-part-ii-the-hidden-cost-of-running-package-registries/)
* **Sonatype:** Maven Central and the Tragedy of the Commons (26/06/2024). Disponível em: [https://www.sonatype.com/blog/maven-central-and-the-tragedy-of-the-commons](https://www.sonatype.com/blog/maven-central-and-the-tragedy-of-the-commons)
* **Sonatype:** Beyond IPs: addressing organizational overconsumption in Maven Central (10/06/2025). Disponível em: [https://www.sonatype.com/blog/beyond-ips-addressing-organizational-overconsumption-in-maven-central](https://www.sonatype.com/blog/beyond-ips-addressing-organizational-overconsumption-in-maven-central)
* **The Register:** Open source devs consider making hogs pay for every download (28/02/2026). Disponível em: [https://www.theregister.com/software/2026/02/28/open-source-package-repositories-face-sustainability-crisis/5106934](https://www.theregister.com/software/2026/02/28/open-source-package-repositories-face-sustainability-crisis/5106934)
* **Sonatype:** 429 Too Many Requests and Maven Central consumption limits. Disponível em: [https://central.sonatype.org/faq/429-error/](https://central.sonatype.org/faq/429-error/)
* **PyPI:** How AWS powers PyPI and the PSF (14/08/2026). Disponível em: [https://blog.pypi.org/posts/2026-08-14-how-aws-powers-pypi-and-the-psf/](https://blog.pypi.org/posts/2026-08-14-how-aws-powers-pypi-and-the-psf/)
* **Eclipse Foundation:** Scaling the Open VSX Registry responsibly with rate limiting (11/02/2026). Disponível em: [https://blogs.eclipse.org/post/christopher-guindon/scaling-open-vsx-registry-responsibly-rate-limiting](https://blogs.eclipse.org/post/christopher-guindon/scaling-open-vsx-registry-responsibly-rate-limiting)
