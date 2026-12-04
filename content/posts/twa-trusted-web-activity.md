---
title: "TWA: o site que vira app Android"
slug: "twa-trusted-web-activity"
date: "2026-12-04"
excerpt: "O que é uma Trusted Web Activity, como ela prova que o site e o app são do mesmo dono, e as vantagens e desvantagens que pesaram ao trocar um app Capacitor por uma TWA."
tags:
  - android
  - pwa
  - web
published: true
---

**TL;DR;** Uma Trusted Web Activity (TWA) é um app Android que abre o seu site no navegador do aparelho, em tela cheia e sem barra de endereço. O site prova que é dono do app por um arquivo `assetlinks.json`. A grande vantagem é que cada deploy do site chega ao app sem publicar nova versão na loja. As desvantagens são depender de um navegador compatível, ter acesso limitado a recursos nativos, acertar a chave no `assetlinks.json` e, para quem migra de um app híbrido, perder os dados guardados no aparelho. Usei isso no LIRAa Fácil, um app que mantenho para ajudar equipes municipais a fazer o Levantamento Rápido de Índices para *Aedes aegypti* (LIRAa), inclusive sem internet. Conto aqui o que pesou na troca.

### O que é

A TWA é um recurso do Chrome para levar conteúdo web para dentro de um app Android, de preferência um PWA (Progressive Web App, um site que pode ser instalado e funcionar offline). O app não traz o site dentro dele. Ele só pede ao navegador do usuário para abrir um endereço em tela cheia. Quem desenha a página é o próprio navegador, do mesmo jeito que ele faria numa aba comum, só que sem a barra de endereço e sem os botões.

No Chrome, a TWA funciona a partir da versão 72. A documentação diz que outros navegadores podem implementar o mesmo protocolo, mas não lista quais.

Isso é diferente de um app híbrido feito com Capacitor ou Cordova. Neles, o HTML, o CSS e o JavaScript vão empacotados dentro do APK e rodam numa WebView do próprio app.

### Como o app e o site se reconhecem

O navegador só abre em tela cheia se o site confirmar que o app é dele. Essa confirmação usa o Digital Asset Links: o site publica um arquivo em `/.well-known/assetlinks.json` com o nome do pacote Android e a impressão digital SHA-256 do certificado que assina o app.

```json
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "com.exemplo.app",
    "sha256_cert_fingerprints": ["AB:CD:..."]
  }
}]
```

Se a verificação falhar, o app ainda abre, mas como uma Custom Tab: uma aba do navegador aberta por cima do app, com a barra de endereço no topo. Quando a barra aparece, é sinal de que a verificação falhou.

### Como criar

Existem dois caminhos principais, os dois publicados pela equipe do Chrome:

* **Bubblewrap:** uma ferramenta de linha de comando em Node.js. O `bubblewrap init --manifest=<url do manifest>` lê o Web Manifest do PWA (o arquivo com nome, ícones e cores do site) e gera o projeto Android. O `bubblewrap build` gera o pacote assinado.
* **android-browser-helper:** uma biblioteca Android para quem prefere montar o projeto no Android Studio e controlar os detalhes.

No LIRAa Fácil usei o android-browser-helper direto, num projeto Gradle pequeno que só define nome, ícone, cores e o endereço do site.

### Vantagens

* **Atualização pelo deploy do site:** esse foi o motivo da troca no LIRAa Fácil. O app da loja, feito com Capacitor, estava com uma versão de abril de 2025, muito atrás do site, porque cada mudança exigia gerar e publicar um novo pacote. Com a TWA, o que vai para o site já aparece no app. Só mudanças no próprio app, como nome, ícone, cores, permissões ou o endereço do site, pedem nova versão na loja.
* **Um código só:** o app Android é o próprio site. Não existe uma segunda base para manter.
* **Mesmo comportamento do navegador:** o service worker, o modo offline e o login funcionam igual ao site, porque é o mesmo navegador rodando.
* **Pacote pequeno:** o APK quase não tem código. É uma casca que aponta para um endereço.

### Desvantagens

* **Depende do navegador do aparelho:** a TWA precisa de um navegador compatível. Sem nenhum, abre como Custom Tab. O android-browser-helper ainda permite configurar uma WebView como último recurso.
* **Acesso limitado ao nativo:** um app TWA pode ter telas nativas, mas cada tela é ou web ou nativa. O app não consegue colocar um componente nativo no meio da página. O README do android-browser-helper traz delegações prontas para notificações, localização e Play Billing (o sistema de pagamentos da Play). O resto fica limitado ao que a web oferece.
* **A chave certa no `assetlinks.json`:** a Play Store pode assinar o app com uma chave dela, diferente da chave de upload que você usa no seu computador. O arquivo precisa da impressão digital da **chave de assinatura da Play**, que fica na Play Console. A documentação do Chrome aponta a assinatura errada como causa comum de falha na verificação.
* **O endereço fica preso no app:** no LIRAa Fácil, vi que os dados guardados pelo site ficam no navegador, separados por endereço. Trocar o domínio depois exigiria nova versão na loja e faria o usuário perder o que estava guardado no aparelho. Por isso usei um domínio próprio desde o começo, e não o endereço gerado pela hospedagem.
* **Migração de um app híbrido perde dados locais:** no app Capacitor, os dados ficavam na WebView do próprio app. A TWA usa o armazenamento do navegador, que é outro lugar. No LIRAa Fácil, a TWA saiu como atualização do mesmo app na loja, e a nota da versão pede que o usuário envie ou baixe os levantamentos antes de atualizar.

### Quando faz sentido

Minha leitura é que a TWA é a melhor opção quando o produto já é um bom PWA e o app Android existe principalmente para estar na loja e ter um ícone na tela inicial. Foi o caso do LIRAa Fácil: o navegador do computador é o alvo principal, e o Android só precisava acompanhar o site.

Se o app depende de recursos nativos em várias telas, como Bluetooth, câmera com processamento próprio ou integração profunda com o sistema, um app híbrido ou nativo continua fazendo mais sentido.

### Referências

* **Chrome for Developers:** Trusted Web Activity overview. Disponível em: [https://developer.chrome.com/docs/android/trusted-web-activity](https://developer.chrome.com/docs/android/trusted-web-activity)
* **Chrome for Developers:** Quick start guide. Disponível em: [https://developer.chrome.com/docs/android/trusted-web-activity/quick-start](https://developer.chrome.com/docs/android/trusted-web-activity/quick-start)
* **Chrome for Developers:** Android concepts for web developers. Disponível em: [https://developer.chrome.com/docs/android/trusted-web-activity/android-for-web-devs](https://developer.chrome.com/docs/android/trusted-web-activity/android-for-web-devs)
* **GitHub (GoogleChromeLabs):** Bubblewrap. Disponível em: [https://github.com/GoogleChromeLabs/bubblewrap](https://github.com/GoogleChromeLabs/bubblewrap)
* **GitHub (GoogleChrome):** android-browser-helper. Disponível em: [https://github.com/GoogleChrome/android-browser-helper](https://github.com/GoogleChrome/android-browser-helper)
* **Google for Developers:** Digital Asset Links, Getting Started. Disponível em: [https://developers.google.com/digital-asset-links/v1/getting-started](https://developers.google.com/digital-asset-links/v1/getting-started)
