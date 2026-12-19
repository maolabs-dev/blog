---
title: "Como confiar num LLM lendo documentos longos sem gastar uma fortuna"
slug: "confiar-llm-documentos-longos"
date: "2026-12-18"
excerpt: "Em vez de pagar para estruturar o documento inteiro, peça o valor e o trecho literal, e deixe o código conferir se o trecho existe. Testei a ideia na Lei de Licitações, com 15 perguntas e três modelos baratos."
tags:
  - ia
  - arquitetura
published: true
---

**TL;DR;** Para extrair informação de um documento longo, não é preciso transformá-lo inteiro em dados estruturados. Mande o texto corrido e peça duas coisas para cada pergunta: o valor e o trecho literal de onde ele saiu. O código procura o trecho no original, e um segundo modelo, que lê só o artigo ou a cláusula onde o trecho está, confere se o texto afirma mesmo aquilo. O que não passa vai para uma pessoa. Testei na Lei de Licitações, com três modelos baratos: os valores vieram todos certos, e a conferência pegou um trecho que o modelo tinha alterado. A leitura da lei inteira custou de US$ 0,008 a US$ 0,07.

### O problema

O caso é comum: um contrato, um edital ou uma lei com dezenas de páginas, e uma lista de informações para tirar dali. Prazo, multa, garantia, quem assina.

O caminho que parece mais seguro é pedir ao LLM que converta o documento inteiro em JSON, com cada cláusula no seu campo, e consultar o JSON depois. Ele tem dois problemas:

* **Custa caro.** Reescrever o documento gera uma saída do tamanho da entrada, e a saída custa mais. Nos três modelos que usei aqui, o token de saída custa cinco vezes o de entrada. Pelas minhas contas, reescrever a lei do teste abaixo custaria cerca de cinco vezes o que custou fazer as 15 perguntas, sem contar a consulta ao JSON depois.
* **Não resolve a confiança.** Se o modelo trocou um prazo ao montar o JSON, o erro fica guardado num campo bem formatado, sem nada que aponte para o original.

Também dá para encher o prompt de marcações, com número de página e código de cláusula em cada linha, para o modelo dizer de onde tirou a resposta. Só que isso é mais texto que não ajuda a responder. Um relatório da Chroma, empresa que faz um banco de dados para aplicações de IA, avaliou 18 LLMs em 2025 e mostrou que o desempenho cai conforme a entrada cresce, mesmo em tarefas simples.

### Antes de tudo: é decisão ou extração?

Vale um teste antes de escolher o modelo: dá para escrever todas as respostas possíveis antes de ver o documento?

* **Se dá, é decisão.** "O contrato tem cláusula de reajuste?" parece extração, mas é uma pergunta de sim ou não. Um [modelo de decisão](/posts/jev-e-kev) resolve: ele não escreve texto, só devolve a probabilidade de "sim", e custa pouco.
* **Se não dá, é extração.** "Qual é o prazo de entrega?" pode ter qualquer resposta. Aqui ainda é preciso um LLM.

Para classificar, prefiro várias perguntas de sim ou não a uma escolha única, porque documentos reais cabem em mais de uma categoria: um aditivo pode mudar o prazo e o valor ao mesmo tempo. Se a lista for mesmo de escolha única, inclua a opção "outro", para o modelo não ser obrigado a escolher errado.

O resto do post trata da extração.

### Peça o trecho, não a estrutura

Em vez de pedir o documento estruturado, mande o texto corrido e peça, para cada pergunta, o valor e o trecho copiado literalmente. A resposta fica assim:

```json
{
  "recurso": {
    "valor": "10 dias úteis",
    "trecho": "a qual deverá proferir sua decisão no prazo máximo de 10 (dez) dias úteis, contado do recebimento dos autos."
  },
  "pagamento": { "valor": null, "trecho": null }
}
```

O `null` é importante. Diga no prompt que o modelo pode responder que não encontrou, senão ele é empurrado a inventar.

A conferência não precisa de IA. É uma busca de texto:

```js
const normalizar = (s) =>
  s.normalize("NFC")
    .replace(/[“”]/g, '"')
    .replace(/[–—]/g, "-")
    .replace(/\s+/g, " ")
    .trim()
    .toLowerCase();

const documento = normalizar(textoOriginal);

function conferir(resposta) {
  if (!resposta.trecho) return "o modelo não encontrou a resposta";

  const trecho = normalizar(resposta.trecho);
  const posicao = documento.indexOf(trecho);
  if (posicao === -1) return "o trecho não existe no documento";
  if (documento.indexOf(trecho, posicao + 1) !== -1) return "o trecho aparece mais de uma vez";

  return null; // passou: segue para o segundo modelo
}
```

A normalização evita falso alarme com espaço, aspas e quebra de linha. Se mesmo assim o trecho não aparecer, o mais provável é que o modelo tenha inventado ou mexido no texto. Em PDF há outras causas, como palavra hifenizada no fim da linha ou cabeçalho no meio da frase, e vale limpar isso antes.

O trecho repetido também precisa de cuidado: uma frase curta pode aparecer em duas cláusulas, e o código não teria como saber de qual delas a resposta saiu.

A posição encontrada resolve também o problema das páginas. O código guarda, fora do prompt, onde começa cada página ou cláusula no texto normalizado. O modelo lê texto limpo, e a posição do trecho diz depois em que página ele está.

A ideia não é só minha. A documentação da Anthropic recomenda pedir citações literais antes da tarefa em documentos com mais de 20 mil tokens, e a API do Claude tem um recurso de citações que já devolve o trecho com a localização. Um artigo deste mês, o gTrex, propõe justamente um verificador sem IA para os trechos citados, que leva menos de um quinto de milissegundo por trecho.

### O teste: 15 perguntas para a Lei de Licitações

Usei a Lei 14.133/2021, com o texto vigente publicado pelo Planalto. São cerca de 42 mil palavras, de 60 mil a 106 mil tokens dependendo do modelo. Fiz 15 perguntas sobre prazos e percentuais:

* **Licitação:** prazo mínimo para propostas na compra de bens por menor preço, prazo para impugnar o edital e prazo para a autoridade superior decidir um recurso.
* **Garantia:** percentual máximo em regra e nas obras de grande vulto.
* **Contrato:** prazo inicial e vigência máxima dos serviços contínuos, limite de acréscimo em geral e em reformas, e prazo para implantar o programa de integridade.
* **Sanções:** multa máxima, e duração máxima do impedimento de licitar e da declaração de inidoneidade.
* **Sem resposta na lei, de propósito:** em quantos dias a nota fiscal deve ser paga e qual é o percentual diário da multa de mora.

Antes de rodar, montei o gabarito com o valor e o artigo de cada resposta. Um script comparou os dois com o que os modelos devolveram.

Mandei a lei inteira, com todas as perguntas juntas, para três modelos baratos: Claude Haiku 5.5, GPT-6 Luna e Gemini 3.8 Flash. Três rodadas em cada um.

* **Valores:** certos nas 117 respostas que existem na lei (13 perguntas, três modelos, três rodadas).
* **Perguntas sem resposta:** os três modelos devolveram `null` nas duas, em todas as rodadas.
* **Trechos:** 116 dos 117 existiam no original, letra por letra.
* **Custo:** na primeira leitura, US$ 0,008 no Luna, US$ 0,06 no Haiku e US$ 0,07 no Gemini. Nas rodadas seguintes, o Luna e o Gemini ficaram mais baratos porque reaproveitaram o documento em cache. No Haiku isso não aconteceu: na API da Anthropic, o cache precisa ser pedido, e eu não pedi.

Dois avisos sobre esses preços. O Haiku cobra cinco vezes mais quando a entrada passa de 100 mil tokens, e a lei deu 106 mil nele: um documento um pouco menor sairia por cerca de um quinto. E o preço do Gemini 3.8 Flash dobra em 1º de janeiro de 2027.

O trecho que falhou é um bom exemplo. Na pergunta sobre o prazo para decidir o recurso, o Luna respondeu "10 (dez) dias úteis", que está certo, e citou:

> A autoridade superior, a qual deverá proferir sua decisão no prazo máximo de 10 (dez) dias úteis, contado do recebimento dos autos.

A lei diz "encaminhará o recurso com a sua motivação **à autoridade superior**, a qual deverá proferir sua decisão...". O modelo remendou o começo para a frase ficar em pé sozinha. Aqui não mudou o sentido, mas é o mesmo tipo de edição que, em outro dia, troca um "poderá" por um "deverá". Lendo só a resposta, é difícil perceber. A busca de texto pega.

### Trecho existir não é trecho sustentar

A busca garante que a frase existe, não que ela diz o que o modelo concluiu. O artigo 125 da lei fala em 25% de acréscimo para obras em geral e em 50% para reformas. Um modelo pode citar o trecho certo e responder com o percentual errado.

É um problema conhecido. Em 2023, pesquisadores avaliaram as citações de quatro buscadores com IA, entre eles o Bing Chat e o Perplexity, no estudo "Evaluating Verifiability in Generative Search Engines". A conclusão foi que só 74,5% das citações sustentavam a frase a que estavam ligadas.

Por isso existe a segunda conferência: perguntar a outro modelo, o validador, que não vê o documento inteiro, se aquele texto afirma aquele valor. É uma pergunta de sim ou não, ou seja, serve para um modelo de decisão. Escrevi 13 afirmações certas, uma por pergunta, e 13 trocadas, a maioria com outro número da própria lei, como 50% no lugar de 25%. Depois pedi a dois modelos de decisão que conferissem cada uma contra os trechos da primeira rodada. Como cada pergunta tinha um trecho por modelo, são 39 conferências de afirmações certas e 39 de trocadas. Usei o Gemini Decision 2 e o Liquid d1.3-ultra, que empataram em primeiro no [teste com as provas do Cebraspe](/posts/modelos-de-decisao-provas-cebraspe). Contei como aceita a afirmação com probabilidade de 0,5 ou mais.

Os dois recusaram todas as trocadas. O problema apareceu nas certas: o Liquid aceitou as 39, mas o Gemini aceitou só 27. O motivo é que alguns trechos não se explicam sozinhos. "Pelo prazo máximo de 3 (três) anos" existe na lei, mas não diz prazo de quê. O validador tinha razão em recusar.

A solução já estava pronta. Como o código sabe em que artigo o trecho foi encontrado, mandei ao validador o artigo inteiro no lugar do trecho. Com isso, os dois aceitaram todas as certas e continuaram recusando todas as trocadas. Aqui são só 13 de cada, porque os três modelos citaram os mesmos artigos e o texto enviado passou a ser igual. Cada conferência usou em média 580 tokens, contra os 60 mil ou mais do documento, e custou menos de um centésimo de centavo de dólar.

O fluxo completo fica assim:

<img src="/img/posts/documentos-longos/fluxo-conferencia.svg" alt="Diagrama do fluxo: o LLM lê o documento inteiro e devolve valor e trecho; o código procura o trecho no original; um segundo modelo lê só aquele artigo e confere o valor; a resposta é aceita. Trecho não encontrado, valor não confirmado ou dúvida vão para revisão humana." width="672" style="max-width:100%;height:auto">

No teste, usei o corte simples de 0,5. Em produção, eu exigiria uma probabilidade mais alta para aceitar sozinho, e é isso que o "com folga" do diagrama quer dizer: o que fica no meio vai para uma pessoa.

### Regras para não estragar a ideia

* **O fiscalizado não chama o fiscal.** Se a conferência for uma ferramenta que o LLM aciona quando acha necessário, o risco é pular justamente quando estiver confiante e errado. Quem chama o validador é o código, sempre.
* **O "não encontrei" também precisa de conferência.** As duas conferências só funcionam quando há um trecho. Se o modelo disser que a informação não existe e estiver errado, nada acusa o erro. Para os campos que deveriam existir, mande o `null` para um segundo LLM ler o documento, ou para uma pessoa.
* **No chat, a ferramenta é o fluxo inteiro.** Se houver um assistente conversando com o usuário, ele aciona o fluxo completo e conta o resultado, sem escolher etapas. Quando o usuário corrige um valor, a correção fica registrada como revisão, com autor e data, e não substitui a resposta em silêncio.
* **Extraia a regra e deixe a conta para o código.** "Noventa dias após a entrega" deve sair como texto, não como uma data que o modelo calculou. Com percentual é igual: o código refaz a conta e compara.
* **Filtro barato nunca conclui "não tem".** Se for preciso selecionar partes do documento antes de mandar ao LLM, o filtro tem que errar para o lado de incluir demais. Com mais de um filtro, some os resultados em vez de exigir que todos concordem. E se nada aparecer, volte ao documento inteiro antes de dizer que não existe.

### A conta que importa é a da revisão humana

Com esses preços, o custo de tokens quase some. O que pesa é o tempo de gente. Se uma pessoa que custa R$ 60 por hora leva dez minutos para revisar uma resposta, são R$ 10, muito mais do que ler a lei inteira em qualquer um dos três modelos.

Então a métrica para acompanhar é a taxa de revisão humana: quantas respostas vão parar na mão de alguém, e quantos erros passam sem ir. O limite de confiança do validador controla essa troca. Ele precisa sair de uma amostra dos seus documentos, rotulada por você, e não de um benchmark. Na [prova do TCU](/posts/modelos-de-decisao-provas-cebraspe), com 185 itens e limite de 90%, o Liquid mandava 45 para revisão e não deixava passar nenhum erro. O modelo da OpenAI mandava 19 e deixava passar 4.

O teste com a lei mostra como essa taxa muda por um detalhe: só de trocar o trecho pelo artigo inteiro, o Gemini parou de recusar 12 respostas certas, que iriam para revisão à toa.

### Minha leitura

Eu começaria pelo desenho mais simples: documento inteiro, valor com trecho literal, busca no código e validador. Filtro de páginas, orquestrador de agentes e banco vetorial só entram quando uma medição mostrar que fazem falta. Com o documento cabendo no contexto e a leitura custando centavos, muitas vezes não fazem.

O meu teste tem limites. É um documento só, bem escrito, com 15 perguntas objetivas, e a Lei de Licitações é tão citada que os modelos provavelmente já a conheciam. Os 100% de acerto não vão se repetir num contrato escaneado e torto. As afirmações trocadas também fui eu que escrevi, e erros reais podem ser mais sutis. Mesmo assim, acho que o método ajuda: quando o modelo errar um valor ou um trecho, a chance de o erro aparecer é bem maior.

### Referências

* **Planalto:** Lei nº 14.133, de 1º de abril de 2021 (01/04/2021). Disponível em: [https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2021/lei/l14133.htm](https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2021/lei/l14133.htm)
* **Chroma:** Context Rot: How Increasing Input Tokens Impacts LLM Performance (14/07/2025). Disponível em: [https://www.trychroma.com/research/context-rot](https://www.trychroma.com/research/context-rot)
* **Anthropic:** Reduce hallucinations. Disponível em: [https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)
* **Anthropic:** Citations. Disponível em: [https://platform.claude.com/docs/en/build-with-claude/citations](https://platform.claude.com/docs/en/build-with-claude/citations)
* **Anthropic:** Pricing. Disponível em: [https://platform.claude.com/docs/en/about-claude/pricing](https://platform.claude.com/docs/en/about-claude/pricing)
* **OpenAI:** Pricing. Disponível em: [https://developers.openai.com/api/docs/pricing](https://developers.openai.com/api/docs/pricing)
* **Google:** Gemini API pricing. Disponível em: [https://aistudio.google.com/docs/pricing](https://aistudio.google.com/docs/pricing)
* **arXiv:** gTrex: Making LLM Extractions Auditable. Compliance-Grade Provenance with Five Levels of Grounding and Guarded Repair (06/12/2026). Disponível em: [https://arxiv.org/abs/2612.09958](https://arxiv.org/abs/2612.09958)
* **arXiv:** Evaluating Verifiability in Generative Search Engines (19/04/2023). Disponível em: [https://arxiv.org/abs/2304.09848](https://arxiv.org/abs/2304.09848)
