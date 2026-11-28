---
title: "MCP Apps: de experimento da comunidade a extensão oficial"
slug: "mcp-apps-historico"
date: "2026-11-01"
excerpt: "Um histórico curto de como o MCP ganhou interfaces interativas: do MCP-UI e do Apps SDK da OpenAI até a primeira extensão oficial do protocolo, e o que vem pela frente."
tags:
  - mcp
  - ia
  - arquitetura
published: true
---

**TL;DR;** O MCP nasceu em novembro de 2024 para conectar modelos a ferramentas e dados, mas as ferramentas só devolviam conteúdo estático, como texto, imagens ou JSON. Em 2025, o projeto comunitário MCP-UI e o Apps SDK da OpenAI mostraram que dava para entregar interfaces interativas por cima do protocolo, cada um do seu jeito. Em novembro de 2025 os dois caminhos foram unificados numa proposta, o SEP-1865, e em janeiro de 2026 o MCP Apps virou a primeira extensão oficial do MCP. A especificação de julho de 2026 formalizou o modelo de extensões. O próximo passo ainda está em aberto.

### Antes: sem interface

Quando a Anthropic lançou o Model Context Protocol, em 25 de novembro de 2024, a proposta era padronizar como um assistente de IA acessa ferramentas e fontes de dados. Uma ferramenta MCP recebia uma chamada e devolvia um resultado, normalmente texto ou JSON. Quem decidia como mostrar aquilo ao usuário era o modelo, escrevendo uma resposta.

Isso funciona bem para perguntas simples. Uma tabela gerada pelo modelo pode sair diferente a cada execução, e não há garantia de que os números foram copiados sem erro. Um formulário, um mapa ou um gráfico interativo simplesmente não cabem numa resposta de texto.

### 2025: dois caminhos paralelos

O primeiro caminho veio da comunidade. O **MCP-UI**, lançado em maio de 2025 por Ido Salomon e Liad Yosef, propôs que um servidor MCP pudesse devolver recursos de interface, identificados pelo esquema `ui://`, para o cliente renderizar. O projeto chegou a suportar três tipos de conteúdo (HTML, URL externa e *remote DOM*, em que um script isolado monta a interface com os componentes visuais do próprio cliente) e definiu um modelo de comunicação nos dois sentidos entre a interface e o aplicativo que a exibe, com tipos de mensagem próprios, como `tool`, `intent` e `prompt`. Postman, Hugging Face, Shopify, Goose e ElevenLabs estão entre as empresas que adotaram o projeto.

O segundo caminho veio da OpenAI. No DevDay, em 6 de outubro de 2025, ela apresentou os apps dentro do ChatGPT e o **Apps SDK**, em versão preview. O SDK usava o MCP como base, mas com convenções próprias para a interface: a ferramenta indicava nos metadados um template HTML, e a interface conversava com o ChatGPT por um objeto que ele injetava na página, o `window.openai`.

Os dois provaram que havia demanda. O problema é que eram dois jeitos diferentes de fazer a mesma coisa. Quem quisesse que o mesmo servidor mostrasse interface no ChatGPT e em outros clientes precisava manter adaptações separadas.

### Novembro de 2025: a proposta unificada

Em 21 de novembro de 2025 foi publicado o **SEP-1865**, a proposta do MCP Apps. SEP é a sigla de Specification Enhancement Proposal, o processo formal para propor mudanças no protocolo. Entre os autores estavam os criadores do MCP-UI, mantenedores do MCP e engenheiros da Anthropic e da OpenAI. O objetivo declarado era juntar as duas abordagens num único padrão aberto e opcional, que não quebrasse nenhum servidor existente.

Algumas decisões de desenho dessa proposta explicam bem o resultado final:

- **A interface é declarada antes:** em vez de vir embutida no resultado da ferramenta, como fazia o MCP-UI, o template fica num recurso `ui://` que a ferramenta referencia. O cliente pode buscar e revisar esse HTML antes de qualquer execução.
- **Comunicação pelo próprio MCP:** a interface conversa com o cliente usando JSON-RPC, o mesmo formato do resto do protocolo, em vez dos tipos de mensagem do MCP-UI ou de um objeto injetado pelo cliente, como o `window.openai`. A proposta descarta esse objeto global justamente porque cada cliente teria que implementá-lo do seu jeito.
- **Só HTML no começo:** URLs externas e *remote DOM* ficaram para depois. HTML num iframe isolado é o modelo de segurança mais simples e já cobre a maior parte dos casos.

Pouco depois, em 9 de dezembro de 2025, a Anthropic doou o MCP para a recém-criada Agentic AI Foundation, ligada à Linux Foundation, ao lado do goose da Block e do AGENTS.md da OpenAI. O protocolo passou a ter governança neutra justamente quando a extensão estava sendo finalizada.

### Janeiro de 2026: extensão oficial

Em 26 de janeiro de 2026, os mantenedores do MCP anunciaram o **MCP Apps** como a primeira extensão oficial do protocolo, descrita como pronta para produção. O suporte inicial veio no Claude (web e desktop), no Goose, no VS Code Insiders e no ChatGPT, que começou a liberar naquela mesma semana.

Na prática, uma ferramenta passa a apontar para a interface que deve ser exibida junto com o resultado:

```json
{
  "name": "grafico_de_vendas",
  "description": "Mostra as vendas do período em um gráfico interativo",
  "_meta": { "ui": { "resourceUri": "ui://vendas/grafico" } }
}
```

O cliente busca esse recurso, renderiza o HTML num iframe com permissões restritas e troca mensagens JSON-RPC com ele via `postMessage`. Do lado da interface, o pacote `@modelcontextprotocol/ext-apps` oferece uma classe `App` com métodos para receber o resultado da ferramenta, chamar outras ferramentas do servidor e atualizar o contexto que o modelo enxerga.

A segurança se apoia em quatro pontos: o iframe isolado, o template declarado com antecedência (que o cliente pode revisar), mensagens que podem ser registradas e auditadas, e a possibilidade de pedir confirmação do usuário antes de a interface disparar uma ferramenta.

### Julho de 2026: extensões viram regra

A especificação de 28 de julho de 2026 foi uma das maiores mudanças do protocolo. O núcleo ficou sem estado: acabaram o handshake `initialize` e o identificador de sessão, e cada requisição passou a carregar o que precisa. O anúncio não diz se isso muda algo para as interfaces. O que importa para o MCP Apps é o que veio junto: um **modelo formal de extensões**. O MCP Apps deixou de ser uma exceção e passou a ser uma extensão entre outras, ao lado de Tasks (para trabalhos longos) e de uma extensão de autorização corporativa.

Em setembro, segundo a Scott Logic, o ChatGPT, que começou com as convenções do Apps SDK, já suportava o MCP Apps de forma nativa. Claude e o Copilot Chat do VS Code também. O mesmo texto, porém, avalia o suporte dos clientes como fraco e ainda correndo atrás.

### Os próximos caminhos

O roteiro publicado em 22 de agosto de 2026 tem cinco prioridades: mensagens entre agentes, unificação do transporte HTTP, identidade e segurança de agentes, primitivas melhores e a experiência de quem usa os SDKs. O MCP Apps não aparece entre elas. Minha leitura é que isso é sinal de maturidade, não de abandono: a extensão já tem versão estável e evolui no seu próprio repositório, onde há um rascunho em desenvolvimento.

Minha leitura é que alguns caminhos são prováveis:

- **Mais tipos de conteúdo:** o SEP-1865 deixou explícito que HTML era só o primeiro formato. URLs externas e *remote DOM*, que o MCP-UI já suportava, são candidatos naturais.
- **Mais clientes:** no lançamento, JetBrains, AWS (Kiro) e Google DeepMind (Antigravity) disseram que estavam avaliando a adoção. A lista de clientes no repositório da extensão já inclui ferramentas como Postman e MCPJam, mas o suporte ainda varia bastante.
- **Entrada no núcleo:** o roteiro de agosto prevê levar a extensão Tasks para dentro da especificação principal. Eu não me surpreenderia se o MCP Apps seguisse o mesmo caminho no futuro, mas não há nada anunciado nesse sentido.
- **Experimentação mais barata:** o mecanismo de extensões permite que grupos de trabalho testem ideias em repositórios `experimental-ext-` antes de uma proposta formal, o que deve acelerar novas variações de interface.

O que mais me chama atenção nessa história é o caminho que ela percorreu: um projeto da comunidade provou a ideia, uma empresa grande validou a demanda, e as duas abordagens viraram um padrão aberto em cerca de oito meses, de maio de 2025 a janeiro de 2026. Para quem constrói servidores MCP, a consequência prática é que dá para escrever a interface uma vez e exibi-la em vários clientes, desde que se teste em cada um, porque o suporte ainda varia.

### Referências

* **Anthropic:** Introducing the Model Context Protocol (25/11/2024). Disponível em: [https://www.anthropic.com/news/model-context-protocol](https://www.anthropic.com/news/model-context-protocol)
* **The New Stack:** MCP-UI Creators on Why AI Agents Need Rich User Interfaces. Disponível em: [https://thenewstack.io/mcp-ui-creators-on-why-ai-agents-need-rich-user-interfaces/](https://thenewstack.io/mcp-ui-creators-on-why-ai-agents-need-rich-user-interfaces/)
* **Simon Willison:** OpenAI DevDay 2025 live blog (06/10/2025). Disponível em: [https://simonwillison.net/2025/Oct/6/openai-devday-live-blog/](https://simonwillison.net/2025/Oct/6/openai-devday-live-blog/)
* **OpenAI:** Introducing apps in ChatGPT and the new Apps SDK (06/10/2025). Disponível em: [https://openai.com/index/introducing-apps-in-chatgpt/](https://openai.com/index/introducing-apps-in-chatgpt/)
* **OpenAI:** Apps SDK, referência da API `window.openai` (legada). Disponível em: [https://developers.openai.com/apps-sdk/reference](https://developers.openai.com/apps-sdk/reference)
* **AI Engineer:** MCP-UI: Extending the Frontier, Liad Yosef e Ido Salomon. Disponível em: [https://ai.engineer/talks/mcp-ui-extending-the-frontier-liad-yosef-and-ido-salomon-mcp-apps](https://ai.engineer/talks/mcp-ui-extending-the-frontier-liad-yosef-and-ido-salomon-mcp-apps)
* **MCP Blog:** MCP Apps: Extending servers with interactive user interfaces (21/11/2025). Disponível em: [https://blog.modelcontextprotocol.io/posts/2025-11-21-mcp-apps/](https://blog.modelcontextprotocol.io/posts/2025-11-21-mcp-apps/)
* **Model Context Protocol:** SEP-1865, MCP Apps: Interactive User Interfaces for MCP. Disponível em: [https://modelcontextprotocol.io/seps/1865-mcp-apps-interactive-user-interfaces-for-mcp](https://modelcontextprotocol.io/seps/1865-mcp-apps-interactive-user-interfaces-for-mcp)
* **Anthropic:** Donating MCP to the Agentic AI Foundation (09/12/2025). Disponível em: [https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation)
* **MCP Blog:** MCP Apps: Bringing UI Capabilities To MCP Clients (26/01/2026). Disponível em: [https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/)
* **The Register:** Claude can now disgorge interface elements from other apps (26/01/2026). Disponível em: [https://www.theregister.com/special-features/2026/01/26/claude-supports-mcp-apps-presents-ui-within-chat-window/4645652](https://www.theregister.com/special-features/2026/01/26/claude-supports-mcp-apps-presents-ui-within-chat-window/4645652)
* **GitHub:** modelcontextprotocol/ext-apps. Disponível em: [https://github.com/modelcontextprotocol/ext-apps](https://github.com/modelcontextprotocol/ext-apps)
* **MCP Blog:** The 2026-07-28 Specification (28/07/2026). Disponível em: [https://blog.modelcontextprotocol.io/posts/2026-07-28/](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
* **MCP Blog:** The New MCP Roadmap (22/08/2026). Disponível em: [https://blog.modelcontextprotocol.io/posts/mcp-roadmap/](https://blog.modelcontextprotocol.io/posts/mcp-roadmap/)
* **Scott Logic:** MCP Apps: Your UI, Their Chat (16/09/2026). Disponível em: [https://blog.scottlogic.com/2026/09/16/mcp-apps-your-ui-their-chat.html](https://blog.scottlogic.com/2026/09/16/mcp-apps-your-ui-their-chat.html)
