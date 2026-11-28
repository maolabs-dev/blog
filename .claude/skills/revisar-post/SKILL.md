---
name: revisar-post
description: Revisa um rascunho de post do blog (content/posts/*.md) com quatro revisores sem contexto da conversa (leitor, fatos, links e estilo) e consolida os achados antes do push. Use quando o usuário pedir para revisar um post, ou antes de publicar um post novo.
---

# Revisar post

Adaptação da ideia do Elephant-Goldfish Model (google/elephant-goldfish-model): quem escreveu o post (você, nesta conversa) é o "elefante" e conhece o contexto todo. Os revisores são "peixinhos": começam do zero, só com o arquivo, e por isso enxergam o que o autor não vê.

## Passos

1. **Escolha o post.** Use o caminho que o usuário passou. Sem caminho, pegue o arquivo de `content/posts/` alterado mais recentemente (`git status` e depois `git log`). Confirme o arquivo em uma linha antes de seguir.
2. **Chame os quatro revisores em paralelo**, numa única mensagem, com o Agent tool:
   - `post-leitor`: compreensão e clareza
   - `post-fatos`: afirmações, datas e números contra as fontes
   - `post-links`: se cada link abre e leva ao que o texto diz
   - `post-estilo`: o jeito de escrever do Gleyton e o formato do blog

   Se o tipo de agente não existir (os arquivos de `.claude/agents/` só carregam no início da sessão), use `general-purpose` com o prompt "Leia `.claude/agents/<nome>.md` e siga as instruções dele como suas, respeitando as ferramentas que ele lista. Revise o post `<caminho>`."

   O prompt de cada um leva **só o caminho do arquivo** e, se houver, o intervalo de linhas alterado. Não passe resumo, intenção, nem o que foi discutido na conversa: o valor deles está em não saber.
3. **Consolide.** Junte os achados repetidos, descarte o que for engano do revisor (você tem o contexto para julgar, e diga em uma linha por que descartou) e ordene por gravidade: 🔴 bloqueia publicação, 🟡 vale corrigir, ⚪ detalhe.
4. **Mostre o resumo do leitor** ao lado do TL;DR do post. Se o resumo dele não bate com o que o post quer dizer, isso é o achado mais importante.
5. **Não edite nada ainda.** Apresente a lista e pergunte quais correções aplicar. Depois de aplicar, não faça push sem o "pode pushar" do usuário.
