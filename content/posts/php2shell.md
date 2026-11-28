---
title: "php2shell: atualizei o blog no dia seguinte ao patch"
slug: "php2shell"
date: "2026-10-22"
excerpt: "Duas falhas críticas no PHP permitem executar código remotamente sem login. Como conferi se o blog estava exposto e o que fiz para corrigir."
tags:
  - seguranca
  - php
  - devops
published: true
---

**TL;DR;** Em 21 de outubro de 2026 o PHP lançou correções para duas falhas críticas, apelidadas de "php2shell" (CVE-2026-109618 e CVE-2026-109619). Elas permitem execução remota de código sem autenticação em qualquer PHP que atenda requisições web. Este blog roda em PHP com FrankenPHP e estava na versão 8.3.31, vulnerável. Fixei a imagem base na 8.3.36, o pipeline fez o deploy e a produção já está corrigida.

### O que aconteceu

As duas falhas receberam nota 9.2 no CVSS v4.0. Uma está no tratamento de falta de memória, que deixa dados da requisição inicializados pela metade. A outra envolve um estado interno da requisição que continua sendo usado depois de a memória ter sido liberada.

O alcance é o que assusta: PHP-FPM, mod_php, php-cgi, FrankenPHP e LiteSpeed estão todos na lista. O próprio time do PHP aponta o mod_php como o cenário de maior risco, porque o ataque demonstrado dispara antes de qualquer código da aplicação rodar. Para o FrankenPHP, que é o caso deste blog, nenhuma das fontes diz se o risco é maior ou menor que no PHP-FPM. Ele aparece na lista dos afetados, e isso já basta para atualizar. No dia da correção, o PHP disse não conhecer nenhum exploit funcional.

As versões corrigidas são **8.5.12, 8.4.27, 8.3.36 e 8.2.35**. Para a 8.1 ou anterior não há release oficial: o time de segurança do PHP publicou só correções mínimas em código-fonte para 7.4, 8.0 e 8.1, e da 5.4 à 7.3 não há correção nenhuma. A orientação da CISA é tirar esses sistemas do ar até migrar.

**Atualização (28/11/2026):** o quadro piorou nos dias seguintes ao post. Em 24 de outubro, um pesquisador relatou exploração bem-sucedida contra honeypots com mod_php, e em 26 de outubro a CISA incluiu as duas falhas no seu catálogo de vulnerabilidades exploradas ativamente.

### Conferindo o blog

A primeira pergunta foi simples: qual PHP está rodando de verdade em produção? O Dockerfile dizia `dunglas/frankenphp:1-php8.3-alpine`, mas essa tag é flutuante. O que importa é a imagem que estava no pod:

```bash
kubectl exec -n maolabs deploy/maolabs-blog -- php -v
# PHP 8.3.31 (cli) (built: May  7 2026 16:48:36) (ZTS)
```

8.3.31 está abaixo da 8.3.36. Vulnerável.

A tag flutuante não tinha ajudado porque a imagem só é reconstruída quando há um push no repositório, e entre maio e outubro não houve nenhum. A base ficou parada no último build.

Saber que estava vulnerável não diz se alguém aproveitou. No dia seguinte à correção, olhei os logs do ingress e o estado do servidor. De 14 a 23 de outubro o blog recebeu 252 requisições, quase todas de robôs atrás do `robots.txt` e do sitemap. Do aviso prévio, em 20 de outubro, até a correção, só houve GETs comuns: nenhum POST, nenhuma requisição grande, nenhuma queda do PHP. Não encontrei sinal de invasão, com a ressalva de que os logs só cobrem alguns dias.

### A correção

A imagem do FrankenPHP com o PHP 8.3.36 já tinha sido publicada no Docker Hub. Em vez de apenas refazer o build e torcer para o cache não reaproveitar a base antiga, troquei a tag por uma que fixa a versão do PHP:

```dockerfile
FROM dunglas/frankenphp:1-php8.3.36-alpine
```

Essa tag ainda acompanha as atualizações do FrankenPHP e do Alpine, mas o PHP fica preso na 8.3.36. Para fixar a imagem inteira, seria preciso incluir também a versão do FrankenPHP na tag ou usar o digest da imagem.

Um commit, um push, e o pipeline do GitHub Actions fez o resto: teste, build, envio da imagem e reinício do deployment no Kubernetes. Poucos minutos depois:

```bash
kubectl exec -n maolabs deploy/maolabs-blog -- php -v
# PHP 8.3.36 (cli) (built: Oct 21 2026 22:54:28) (ZTS)
```

### O que fica

Com o PHP fixo, novas correções do PHP não entram sozinhas. Na prática isso já acontecia antes: com a tag flutuante, o patch só entrava se alguém fizesse um build. A diferença é que agora a versão está escrita no Dockerfile. Minha leitura é que a troca vale a pena, porque deixa explícito o que está em produção, desde que alguém acompanhe os alertas de segurança.

E a lição mais útil foi conferir o que realmente está rodando, não o que o arquivo de configuração diz. A tag `1-php8.3-alpine` passava a impressão de estar atualizada, mas o pod continuava com uma imagem de maio.

### Referências

* **PHP.net:** Security advisory: Critical remote code execution vulnerabilities, update now (21/10/2026). Disponível em: [https://www.php.net/archive/2026.php#2026-10-21-5](https://www.php.net/archive/2026.php#2026-10-21-5)
* **CISA:** Critical Vulnerabilities in PHP Require Immediate Patching (21/10/2026). Disponível em: [https://www.cisa.gov/news-events/alerts/2026/10/21/critical-vulnerabilities-php-require-immediate-patching](https://www.cisa.gov/news-events/alerts/2026/10/21/critical-vulnerabilities-php-require-immediate-patching)
* **Rapid7:** CVE-2026-109618 and CVE-2026-109619: Critical Unauthenticated Remote Code Execution in PHP (21/10/2026). Disponível em: [https://www.rapid7.com/blog/post/etr-cve-2026-109618-and-cve-2026-109619-critical-unauthenticated-remote-code-execution-in-php/](https://www.rapid7.com/blog/post/etr-cve-2026-109618-and-cve-2026-109619-critical-unauthenticated-remote-code-execution-in-php/)
* **Tenable:** php2shell (CVE-2026-109618, CVE-2026-109619): Frequently asked questions about critical PHP remote code execution vulnerabilities (21/10/2026). Disponível em: [https://www.tenable.com/blog/php2shell-cve-2026-109618-cve-2026-109619-frequently-asked-questions-about-critical-php-remote](https://www.tenable.com/blog/php2shell-cve-2026-109618-cve-2026-109619-frequently-asked-questions-about-critical-php-remote)
