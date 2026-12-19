---
title: "Nove modelos de decisão em duas provas do Cebraspe"
slug: "modelos-de-decisao-provas-cebraspe"
date: "2026-12-17"
excerpt: "Rodei nove modelos de decisão em 355 itens de certo ou errado das provas de auditor da CGU e do TCU. Todos passaram de 89%, menos o Nemotron no TCU, e a maioria não errou nenhum item quando dizia ter mais de 90% de certeza."
tags:
  - ia
  - arquitetura
published: true
---

**TL;DR;** Rodei nove modelos de decisão em duas provas de auditor do Cebraspe, a da CGU (dezembro de 2026) e a do TCU (fevereiro de 2026), somando 355 itens de certo ou errado em português. Na CGU, todos acertaram entre 95,9% e 99,4%. No TCU, que é mais difícil, ficaram entre 89,2% e 96,8%, com uma exceção: o Nemotron, da Nvidia, caiu para 78,4%. Nas duas provas juntas, o Gemini Decision 2 e o Liquid d1.3-ultra empataram em primeiro, com 346 acertos em 355. O dado mais útil não é a acurácia: quando os modelos diziam ter mais de 90% de certeza, quase não erravam. Todos os testes juntos custaram cerca de US$ 0,07.

### Por que provas do Cebraspe

No [post sobre os concorrentes do Jev](/posts/concorrentes-do-jev), escrevi que não há números publicados desses modelos em português e que a medida confiável é a que você faz com os seus dados. Provas de concurso público são um bom teste para isso, em especial as do Cebraspe, uma das maiores bancas que organizam concursos no Brasil. Nas provas dele, cada item é uma afirmação que o candidato julga como certa ou errada. Essa é exatamente a pergunta que um [modelo de decisão](/posts/jev-e-kev) responde: ele devolve a probabilidade de "sim", não um texto.

Usei duas provas de auditor da área de tecnologia da informação:

* **CGU (Controladoria-Geral da União):** prova de Auditor Federal de Finanças e Controle, cargo de Desenvolvimento de Sistemas, aplicada em 13/12/2026. São 170 itens de conhecimentos básicos, complementares e específicos de TI. O gabarito ainda é preliminar: a banca só publica o definitivo depois de analisar os recursos dos candidatos, e pode trocar ou anular respostas.
* **TCU (Tribunal de Contas da União):** prova de Auditor Federal de Controle Externo, orientação Auditoria de Tecnologia da Informação, aplicada em 22/02/2026. São 200 itens de conhecimentos básicos e específicos de TI. Usei o gabarito definitivo e tirei os 15 itens que a banca anulou, o que deixa 185.

As datas importam. A prova da CGU foi aplicada em 13/12, dois ou três dias antes do lançamento do Nemotron, do Gemini Decision 2 e do Jev 1.16, e depois de todos os outros modelos testados. Mesmo nos mais novos, ela chegou tarde demais para entrar no treino. A do TCU e o seu gabarito, ao contrário, já estavam na internet havia meses.

### Como foi o teste

Extraí dos PDFs cada item junto com o seu texto-base: o texto, o caso ou o comando que vem antes de um grupo de itens. Para cada texto-base, mandei uma requisição para a [API de decisões](https://openrouter.ai/docs/guides/features/decisions) do OpenRouter, um serviço que dá acesso a modelos de várias empresas pela mesma API. O texto-base ia como conteúdo, com uma pergunta de sim ou não por item: "O item está certo?". Todos os modelos receberam exatamente a mesma pergunta, sem exemplos e sem ajuste. Contei como "certo" toda resposta com probabilidade de 0,5 ou mais.

Uma chamada com dois itens de metodologias ágeis do TCU fica assim (encurtei o texto dos itens):

```bash
curl https://openrouter.ai/api/v1/decisions \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "google/gemini-decision-2",
    "state": "A respeito de metodologias ágeis, julgue os próximos itens.",
    "questions": {
      "item_196": {
        "type": "noul",
        "instructions": "Julgue o item de prova a seguir, de acordo com o texto-base, a legislação brasileira e a doutrina. O item está CERTO? Item: No desenvolvimento orientado a testes (TDD), o ciclo segue a ordem vermelho-verde-refatorar, sendo vermelho a etapa que consiste em escrever o código de produção necessário para que o teste passe [...]",
        "criteria": {
          "true": "O item está certo: tudo o que ele afirma é correto.",
          "false": "O item está errado: contém ao menos uma afirmação incorreta."
        }
      },
      "item_199": {
        "type": "noul",
        "instructions": "Julgue o item de prova a seguir, [...] O item está CERTO? Item: O desenvolvimento orientado ao comportamento (BDD) estende o conceito do desenvolvimento orientado a testes, focando a colaboração [...] no formato Gherkin.",
        "criteria": { "...": "os mesmos do item anterior" }
      }
    }
  }'
```

A resposta traz, para cada item, a probabilidade de "sim" no campo `noul`, e o custo da chamada:

```json
{
  "model": "google/gemini-decision-2-20261215",
  "answers": {
    "item_196": { "type": "noul", "noul": 0.013, "confidence": 0.987 },
    "item_199": { "type": "noul", "noul": 0.957, "confidence": 0.957 }
  },
  "usage": { "input_tokens": 358, "output_tokens": 0, "cost": 0.0000358 }
}
```

Dois campos merecem explicação:

* **`noul`:** é o nome que a TypeSafe deu à pergunta de sim ou não quando criou a API do Jev, e os outros modelos de decisão adotaram o mesmo formato. Ele aparece duas vezes: em `type`, para dizer que a pergunta é de sim ou não, e como campo da resposta, com a probabilidade de "sim", de 0 a 1. A documentação não explica a origem do nome. O campo `confidence` diz o quanto o modelo está seguro para um lado ou para o outro: nos dois itens, é a maior entre a probabilidade de "sim" e a de "não".
* **`model`:** no pedido, mandei `google/gemini-decision-2`, que é um apelido para a versão mais recente do modelo. Na resposta, o OpenRouter devolve a versão exata que respondeu, com a data dela no fim: `google/gemini-decision-2-20261215`. Se o Google publicar uma versão nova, o apelido pode passar a apontar para ela, e as probabilidades podem mudar. Por isso vale guardar esse código junto com cada resultado, e foi por ele que soube as datas das versões testadas.

O modelo deu 1% de chance de o item 196 estar certo e 96% para o 199. O gabarito concorda: no TDD, a etapa vermelha é escrever o teste que falha, não o código, então o 196 está errado, e o 199 está certo. A chamada custou menos de quatro milésimos de centavo de dólar.

Testei nove modelos: Jev 1.16 e Jev 1.14 (TypeSafe, a empresa que criou o Jev), Gemini Decision 2 e Gemini Decision 1 (Google), Nemotron 3.5 Decision (Nvidia), Microsoft Decision-1.1, Perplexity Decider v1.3, Liquid d1.3-ultra e o modelo de decisões da OpenAI (gpt-6-luna-decisions). O Kev 4B ficou de fora: no OpenRouter, o único provedor dele é marcado como provisório, e a configuração padrão de privacidade da conta não aceita provedores assim.

Para conferir se os modelos estavam lendo os itens, rodei três deles de novo com a pergunta invertida, "O item está errado?": o Gemini Decision 2, o Liquid d1.3-ultra e o Jev 1.16. Se o modelo lê o item, a probabilidade de "errado" deve ser o complemento da de "certo". Foi o que aconteceu: a diferença média entre as duas ficou em cerca de 0,03 ou menos, e o acerto se manteve.

### Os resultados

Acerto em cada prova, CGU primeiro e TCU depois:

* **Gemini Decision 2:** 98,2% e 96,8%
* **Liquid d1.3-ultra:** 99,4% e 95,7%
* **Gemini Decision 1:** 98,8% e 94,6%
* **OpenAI gpt-6-luna-decisions:** 95,9% e 94,6%
* **Jev 1.16:** 97,1% e 93,5%
* **Perplexity Decider v1.3:** 97,1% e 93,0%
* **Microsoft Decision-1.1:** 97,1% e 91,9%
* **Jev 1.14:** 95,9% e 89,2%
* **Nemotron 3.5 Decision:** 96,5% e 78,4%

<img src="/img/posts/modelos-de-decisao/acerto-por-prova.svg" alt="Gráfico com o acerto de cada um dos nove modelos na CGU e no TCU. Todos caem no TCU; o Nemotron cai de 96,5% para 78,4%." width="672" style="max-width:100%;height:auto">

Para comparar, existe uma velha regra de concurseiro: marcar "errado" em todo item com palavras como "somente", "sempre" ou "exclusivamente", e "certo" no resto. Ela acerta 71,8% na CGU e 53,5% no TCU. Chutar a mesma resposta em tudo acerta cerca de 52% nas duas.

Alguns pontos chamam a atenção:

* **O TCU foi mais difícil para todos.** Todos os modelos se saíram pior no TCU, apesar de essa prova estar na internet antes dos modelos e a da CGU não. Por isso, acho que a memória não explica o resultado. A regra das palavras absolutas sugere outra explicação: os itens da CGU dão mais pistas.
* **Português foi a parte mais difícil.** Nos 20 itens de língua portuguesa do TCU, os modelos acertaram de 75% a 95%, e o Nemotron, 60%. Nos específicos de TI, ficaram de 92% a 99%, sem contar o Nemotron. Os itens que mais modelos erraram são de interpretação de texto: num item sobre um sermão do Padre Antônio Vieira, oito dos nove erraram.
* **O Nemotron tende a dizer "certo".** No TCU, ele marcou 120 dos 185 itens como certos, quando o gabarito tem 88. Na CGU, isso não apareceu: ele marcou 88 dos 170 como certos, o mesmo número do gabarito. É um modelo de pesos abertos com 8B de parâmetros.
* **O Jev 1.16 melhorou em relação ao 1.14:** de 95,9% para 97,1% na CGU e de 89,2% para 93,5% no TCU.
* **Juntar os modelos ajuda pouco.** A média das probabilidades dos nove acerta 98,8% na CGU, abaixo do Liquid, e 97,8% no TCU, um ponto acima do Gemini Decision 2.

### O que importa é a confiança

Para quem vai usar um modelo de decisão de verdade, a acurácia média importa menos do que saber quando confiar na resposta. Por isso também medi o que aconteceria se o modelo só respondesse quando a probabilidade passasse de 90% para um lado ou para o outro, deixando o resto para uma pessoa revisar.

<img src="/img/posts/modelos-de-decisao/confianca-tcu.svg" alt="Gráfico com a parte dos itens do TCU que cada modelo respondeu com mais de 90% de certeza e quantos desses ele errou. OpenAI 90% com 4 erros, Gemini Decision 2 88% com 1 erro, Liquid 76% sem erros, Jev 1.16 57% sem erros, Nemotron 64% com 7 erros." width="672" style="max-width:100%;height:auto">

* **Poucos erros acima de 90%:** cinco dos nove modelos não erraram nenhum item com essa confiança, nas duas provas: Liquid d1.3-ultra, Gemini Decision 1, Microsoft Decision-1.1, Jev 1.16 e Jev 1.14. O Gemini Decision 2 e o Perplexity Decider erraram um item cada, no TCU, entre mais de 120 respondidos com essa confiança. O da OpenAI errou quatro em cada prova, e o Nemotron, dois na CGU e sete no TCU.
* **A cobertura cai quando a prova fica difícil:** o Gemini Decision 2 passa de 90% de confiança em 92% dos itens da CGU e em 88% dos do TCU. O Jev 1.16 cai de 77% para 57%. Ele erra pouco porque deixa de ter certeza. Para mim, é esse o comportamento que se quer.
* **Versões diferentes dão confianças diferentes:** o Jev 1.14 só passa de 90% em cerca de 40% dos itens; o 1.16, em 57% a 77%. É o argumento do [post anterior](/posts/concorrentes-do-jev): trocar de versão muda as probabilidades, e o limite de confiança precisa ser recalibrado.

O total de erros diz pouco sobre o risco. O que importa é onde os erros caem. No TCU, o Liquid errou 8 itens e o modelo da OpenAI errou 10, números parecidos. Mas os 8 erros do Liquid estão todos nos itens em que ele não tinha certeza: num sistema que manda esses itens para uma pessoa, nenhum passaria. O da OpenAI responde sozinho mais itens, 165 contra 140, e 4 dos seus erros vieram com mais de 90% de certeza. Em dois deles, os itens sobre o sermão do Vieira, ele deu 0% de chance de estarem certos, e os dois estavam. Esses erros passariam direto, sem ninguém ver.

<img src="/img/posts/modelos-de-decisao/revisao-humana-tcu.svg" alt="Gráfico com um quadrado por item do TCU para quatro modelos. Liquid d1.3-ultra: responde sozinho 140 itens sem erros e manda 45 para revisão. Gemini Decision 2: 163 sozinho com 1 erro, 22 para revisão. OpenAI gpt-6-luna: 165 sozinho com 4 erros, 19 para revisão. Nemotron: 118 sozinho com 7 erros, 67 para revisão." width="672" style="max-width:100%;height:auto">

A escolha, então, é uma troca. Um modelo mais confiante tira mais trabalho da revisão humana, mas deixa passar mais erros. O Liquid custa mais revisão, 45 itens contra 19, e não deixa passar nenhum. O Gemini Decision 2 fica no meio: manda 22 para revisão e deixa passar 1.

### E se o modelo pudesse dizer "não sei"?

Em vez de cortar pela confiança, dá para oferecer a dúvida como resposta. Rodei a prova do TCU de novo nos nove modelos, agora com uma pergunta do tipo `choice`, que escolhe uma entre várias opções: "certo", "errado" ou "revisar", descrita como o caso em que não é possível ter segurança e o item deve ir para uma pessoa.

Quase ninguém usou a saída:

* **Nenhum item para revisão:** Gemini Decision 2, Gemini Decision 1, OpenAI, Microsoft e Perplexity.
* **Poucos itens:** o Jev 1.16 mandou 1, o Jev 1.14 mandou 2, o Liquid, 7, e o Nemotron, 14.

O Liquid mostra bem a diferença. Com o limite de 90%, ele manda 45 itens para revisão e nenhum erro passa. Com a opção "revisar", manda 7 e deixa passar 6 erros. Os 7 foram bem escolhidos, porque ele erraria 5 deles se tivesse que decidir, mas são poucos.

Comparei também as duas formas com o mesmo número de itens revisados, e nenhuma ganhou sempre: os erros que passam ficam próximos. A vantagem do limite é outra: quem decide quanto vai para revisão é você, não o modelo. Testei só uma redação para a opção "revisar", e outra talvez mude o resultado.

### Minha leitura

Para julgar afirmações em português formal, esses modelos já funcionam bem, e o custo é irrelevante: as duas provas nos nove modelos, mais os testes com a pergunta invertida e com a opção "revisar", custaram cerca de US$ 0,07. A diferença entre eles aparece nos itens difíceis e na calibração, não na média. Se eu fosse escolher um para classificar documentos em português hoje, testaria primeiro o Gemini Decision 2 e o Liquid d1.3-ultra, e mediria a taxa de revisão humana com um limite de confiança tirado da minha própria amostra.

O teste tem limites. São só duas provas, da mesma banca e do mesmo tipo de cargo, e o gabarito da CGU ainda pode mudar. Itens no estilo do Cebraspe são comuns na internet em português, então os modelos podem ter visto muitos parecidos, mesmo sem ter visto esses. E acertar prova não é o mesmo que classificar os seus documentos: o teste mostra que vale a pena testar, não que dispensa testar.

### Referências

* **Cebraspe:** CGU 26 AFFC, concurso para Auditor Federal de Finanças e Controle. Disponível em: [https://www.cebraspe.org.br/concursos/CGU_26_AFFC](https://www.cebraspe.org.br/concursos/CGU_26_AFFC)
* **Cebraspe:** TCU 25 AUFC, concurso para Auditor Federal de Controle Externo. Disponível em: [https://www.cebraspe.org.br/concursos/TCU_25_AUFC](https://www.cebraspe.org.br/concursos/TCU_25_AUFC)
* **OpenRouter:** Decisions API. Disponível em: [https://openrouter.ai/docs/guides/features/decisions](https://openrouter.ai/docs/guides/features/decisions)
* **TypeSafe:** Noul. Disponível em: [https://docs.typesafe.ai/primitives/noul](https://docs.typesafe.ai/primitives/noul)
