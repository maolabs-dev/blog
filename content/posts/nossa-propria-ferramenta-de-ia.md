---
title: "Quando a ferramenta de IA é sua, as métricas também são"
slug: "nossa-propria-ferramenta-de-ia"
date: "2026-12-23"
excerpt: "Construímos com IA a nossa própria interface sobre uma CLI de agente. Ela já mede parte da qualidade do trabalho, com dados que ficam na máquina de cada um. Falta medir a carga de quem trabalha."
tags:
  - ia
  - ferramentas
  - produtividade
published: true
---

**TL;DR;** Com IA, ficou viável um grupo pequeno construir a própria ferramenta em vez de se adaptar à dos outros. Fizemos isso: uma camada nossa sobre uma CLI de agente, ligada por um protocolo aberto, o ACP. Ela já mostra se o trabalho precisou ser refeito e quanto tempo ficou parado esperando alguém, com métricas guardadas na máquina de cada um. O próximo passo, que ainda estou estudando, é medir a carga de quem trabalha, sem confundir sinal com diagnóstico.

### O que fizemos

No trabalho, a organização permite usar uma CLI de agente pura: o programa de terminal que conversa com o modelo, lê arquivos e roda comandos. Então criamos, com ajuda da própria IA, a camada que faltava por cima. Eu comecei, mas as melhores ideias vêm do grupo.

A primeira versão é um aplicativo de desktop que junta:

* **terminais e agentes**, organizados por projeto;
* **um quadro de tarefas** que os próprios agentes atualizam, e onde eles esperam a nossa resposta quando têm dúvida;
* **a memória do projeto**, com as decisões e o porquê de cada uma;
* **um modo foco**, que segura os avisos e só deixa passar os lembretes e os agentes que estão esperando resposta.

Talvez isso só faça sentido para nós, e tudo bem. Um produto precisa servir a milhares de pessoas. A nossa ferramenta só precisa servir a um grupo pequeno.

### Isso já tem nome

O laboratório Ink & Switch chama de [software maleável](https://www.inkandswitch.com/essay/malleable-software/) um ecossistema em que qualquer pessoa adapta as ferramentas às suas necessidades com o mínimo de atrito. O ensaio traz um alerta: gerar código com IA não basta se os aplicativos continuam fechados. As peças precisam de encaixe.

No nosso caso, o encaixe é o [ACP](https://agentclientprotocol.com/get-started/introduction), o Agent Client Protocol, que padroniza a conversa entre uma interface e um agente de código. Se amanhã trocarmos o agente por outro que fale ACP, boa parte da nossa camada continua valendo.

<img src="/img/posts/ferramenta-propria/camadas.svg" alt="Diagrama em camadas: a nossa interface conversa por ACP com a CLI do agente, que chama o modelo. Da nossa interface sai também um registro local de eventos, que alimenta um painel de métricas. O histórico do Git aparece tracejado, como próximo passo." width="672" style="max-width:100%;height:auto">

As ferramentas prontas caminham na mesma direção. Em outubro, o Claude Code ganhou os [mods](https://code.claude.com/docs/en/plugins/mods/overview), extensões que criam painéis e comandos e mudam partes da interface. A diferença é que, neles, você personaliza dentro do produto de outra empresa.

### O que as prontas medem

O [painel do Claude Code para empresas](https://code.claude.com/docs/en/analytics) mostra usuários ativos, sessões, linhas aceitas e PRs. São números de uso e volume, para quem administra a conta. Não dizem se o código ficou bom, nem como está quem passou o dia revisando.

Do lado do bem-estar, já existe alguma coisa. O [Reflect](https://www.anthropic.com/news/reflect-with-claude), da Anthropic, tem horário de silêncio e lembrete de pausa, mas o anúncio não fala em Claude Code. O [Tempo](https://trytempo.net/), independente e feito para o Claude Code, mede horas, pausas e tentativas repetidas na máquina da pessoa. Não testei nenhum dos dois.

E o problema é real. Uma [pesquisa](https://arxiv.org/abs/2605.23135) ouviu desenvolvedores duas vezes, com seis meses de intervalo, 95 deles nas duas. Encontrou um paradoxo: a sensação de produtividade se mantém enquanto a experiência de trabalho piora.

### O que a nossa já mede

Como as mensagens passam pela nossa camada, ela anota os eventos num banco local. Nenhum modelo precisa ler as conversas para calcular os números, que são contas simples:

* **Retrabalho:** tarefas dadas como prontas que precisaram ser reabertas, testes e comandos que falharam.
* **Acerto do agente:** turnos que interrompemos, permissões que negamos e turnos gastos por tarefa.
* **Espera:** quanto tempo uma tarefa ficou parada até alguém responder.
* **Nossa avaliação:** ao comentar uma tarefa, dá para marcar "acertou de primeira", "precisou de ajustes" ou "refiz".

O último é o meu preferido. O número mostra o que aconteceu, e a avaliação ajuda a entender por quê.

### O que falta: a carga

Ainda não medimos o cansaço, e nem sei se "medir" é a palavra. O que dá para calcular são sinais:

* maior período seguido sem pausa;
* trabalho fora do horário que a própria pessoa definiu;
* número de agentes rodando ao mesmo tempo;
* permissões aprovadas em poucos segundos, que podem indicar cansaço ou pressa.

Também quero cruzar isso com o Git, para saber quanto do código aceito foi reescrito dias depois.

Só que sinal não é diagnóstico. "Trabalhei quatro horas sem parar" é um fato. "Estou esgotado" é uma interpretação. Por isso, eu compararia cada pessoa só com o histórico dela mesma. E gosto da ideia que um colega deu para a versão que estamos evoluindo no trabalho: perguntar, no fim do dia, "quão cansado você está, de 1 a 5?". Se o cansaço não passa, o caminho é procurar um profissional, não ajustar o gráfico.

### De quem são os dados

Uma empresa grande precisa convencer cada usuário a confiar nela para guardar dados assim. Na nossa ferramenta, as métricas ficam na máquina de cada um. As conversas, não: elas continuam indo para o fornecedor do modelo. E, num computador da empresa, "local" não quer dizer "privado".

Isso só funciona enquanto o painel for da pessoa. No dia em que o indicador de cansaço chegar ao gestor, ele deixa de ser cuidado e vira vigilância.

### Minha leitura

A superpersonalização já é viável num caso específico: ferramentas de uso próprio, feitas por quem sabe programar, sobre uma base que outra pessoa mantém. Tem preço: quando o agente muda ou aparece uma falha de segurança, somos nós que consertamos.

Para mim, compensa, porque a ferramenta passa a responder às nossas perguntas. Quanto eu produzi, qualquer painel mostra. Eu quero saber também se ficou bom e quanto me custou.

### Referências

* **Ink & Switch:** Malleable software: Restoring user agency in a world of locked-down apps (06/2025). Disponível em: [https://www.inkandswitch.com/essay/malleable-software/](https://www.inkandswitch.com/essay/malleable-software/)
* **Agent Client Protocol:** Introduction. Disponível em: [https://agentclientprotocol.com/get-started/introduction](https://agentclientprotocol.com/get-started/introduction)
* **Claude Code Docs:** Mods overview. Disponível em: [https://code.claude.com/docs/en/plugins/mods/overview](https://code.claude.com/docs/en/plugins/mods/overview)
* **Claude:** changelog com o lançamento dos mods (01/10/2026). Disponível em: [https://claude.com/changelog/claude-code-mods](https://claude.com/changelog/claude-code-mods)
* **Claude Code Docs:** Track team usage with analytics. Disponível em: [https://code.claude.com/docs/en/analytics](https://code.claude.com/docs/en/analytics)
* **Anthropic:** Introducing a way to reflect on how you use Claude (09/07/2026). Disponível em: [https://www.anthropic.com/news/reflect-with-claude](https://www.anthropic.com/news/reflect-with-claude)
* **Tempo:** página do projeto. Disponível em: [https://trytempo.net/](https://trytempo.net/)
* **arXiv:** The Impact of AI Coding Assistants on Software Engineering: A Longitudinal Study (22/05/2026). Disponível em: [https://arxiv.org/abs/2605.23135](https://arxiv.org/abs/2605.23135)
