---
title: "Como este blog roda no Kubernetes: Namespace, Deployment, Service e Ingress"
slug: "kubernetes-simplificado"
date: "2026-05-10"
excerpt: "Os manifestos que colocam este blog no ar num k3s de uma VPS só, o que cada peça faz e o que fica fora dos YAMLs."
tags:
  - kubernetes
  - devops
published: true
---

**TL;DR;** Este blog roda num k3s, um Kubernetes enxuto, numa única VPS. Cinco recursos, em três arquivos, colocam ele no ar: um `Namespace` com um `Secret` para a chave da aplicação, um `Deployment` que mantém o container rodando, um `Service` que dá um endereço fixo para ele dentro do cluster e um `Ingress` que recebe o tráfego de fora com HTTPS, mais um `Middleware` do Traefik para redirecionar HTTP. O `Ingress` sozinho não faz nada: ele depende de um Ingress Controller e, para o certificado, do cert-manager, que são instalados à parte. O controller deste blog é o Traefik, que já vem com o k3s. Até novembro de 2026 era o ingress-nginx, que foi aposentado e deixou de receber correções de segurança. Os manifestos abaixo são os que estão no repositório do blog, na pasta `k8s/`.

**Atualização (28/11/2026):** este post foi reescrito com os manifestos reais do blog. A versão original, de maio, usava exemplos genéricos que não funcionavam juntos. No mesmo dia, troquei o ingress-nginx pelo Traefik, e os exemplos já mostram a configuração nova.

### O caminho de uma requisição

Antes dos YAMLs, o caminho inteiro. Quando alguém abre `https://blog.maolabs.com.br`:

1. O DNS aponta para o IP da VPS.
2. O **Ingress Controller** (no meu caso, o Traefik) recebe a conexão nas portas 80 e 443, encerra o TLS e lê as regras dos `Ingress` do cluster.
3. A regra do blog manda a requisição para o **Service** `maolabs-blog-service`.
4. O Service repassa para um dos **Pods** criados pelo **Deployment**, onde o PHP responde.

Cada passo é um recurso diferente, e é por isso que um deploy "simples" tem tantos recursos.

### Namespace e Secret

O `Namespace` é uma pasta lógica dentro do cluster. Ele evita colisão de nomes e facilita enxergar tudo de um projeto de uma vez (`kubectl get all -n maolabs`). Num cluster pequeno, como o meu, a função dele é mais organização do que isolamento.

O `Secret` guarda a `APP_KEY`, a chave que o Laravel usa para criptografar sessões e cookies, fora da imagem e fora do código:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: maolabs
---
apiVersion: v1
kind: Secret
metadata:
  name: blog-secrets
  namespace: maolabs
type: Opaque
stringData:
  APP_KEY: "base64:COLOQUE_SUA_CHAVE_AQUI" # Gere com 'php artisan key:generate --show'
```

O prefixo `base64:` no valor é um formato do Laravel, não tem relação com o Secret. Dois cuidados aqui. O primeiro é que o arquivo no repositório tem só um placeholder: a chave real foi aplicada direto na VPS e nunca entrou no git. Um Secret com o valor verdadeiro em `stringData` é texto puro, e commitar esse arquivo é o mesmo que commitar a senha. O segundo é que, por padrão, o Secret só é codificado em base64 e fica sem criptografia no banco interno do cluster. Ele separa a credencial do código, mas não é um cofre.

### Deployment

O `Deployment` descreve como o Pod deve ser e quantas cópias devem existir. Um Pod é a menor unidade que o Kubernetes executa: um ou mais containers que sobem juntos. O Deployment cria um ReplicaSet, que é quem garante a quantidade de Pods, e troca os Pods aos poucos quando a imagem muda.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: maolabs-blog
  namespace: maolabs
  labels:
    app: maolabs-blog
spec:
  replicas: 1
  selector:
    matchLabels:
      app: maolabs-blog
  template:
    metadata:
      labels:
        app: maolabs-blog
    spec:
      imagePullSecrets:
      - name: ghcr-secret
      containers:
      - name: blog
        image: ghcr.io/maolabs-dev/blog:latest
        ports:
        - containerPort: 80
        env:
        - name: APP_ENV
          value: "production"
        - name: LOG_CHANNEL
          value: "stderr"
        - name: APP_KEY
          valueFrom:
            secretKeyRef:
              name: blog-secrets
              key: APP_KEY
        resources:
          limits:
            cpu: "500m"
            memory: "256Mi"
          requests:
            cpu: "100m"
            memory: "128Mi"
        livenessProbe:
          httpGet:
            path: /up
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 30
        readinessProbe:
          httpGet:
            path: /up
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 10
```

Cortei algumas variáveis de ambiente para caber. As partes que importam:

- **`selector` e `labels`:** o Deployment encontra os seus Pods pelo label `app: maolabs-blog`. O mesmo label vai aparecer no Service.
- **`secretKeyRef`:** é aqui que o Secret da seção anterior entra no container, como variável de ambiente.
- **`resources`:** os limites de CPU e memória ficam no template do Pod, por container. `requests` é o que o scheduler reserva (`100m` é um décimo de CPU), e `limits` é o máximo: acima do limite de CPU o container fica mais lento, e acima do de memória ele é encerrado e reiniciado.
- **Probes:** o Laravel expõe `/up`. A `readinessProbe` segura o tráfego até o Pod responder, e a `livenessProbe` reinicia o container se ele travar.
- **`imagePullSecrets`:** a imagem fica no GHCR, o registro de containers do GitHub. Se ela for privada, o cluster precisa de um Secret com credenciais de acesso, aqui o `ghcr-secret`, criado à parte com `kubectl create secret docker-registry`.

### Service

O IP de um Pod muda toda vez que ele é recriado. O `Service` dá um nome e um IP fixos dentro do cluster e repassa o tráfego para os Pods que têm o label do `selector`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: maolabs-blog-service
  namespace: maolabs
spec:
  selector:
    app: maolabs-blog
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
```

`port` é a porta do Service, e `targetPort` é a do container. Aqui as duas são 80, mas não precisam ser iguais. O tipo `ClusterIP` deixa o Service acessível só de dentro do cluster: quem fala com o mundo é o Ingress.

### Ingress

O `Ingress` é uma lista de regras: para tal host e tal caminho, mande para tal Service. No mesmo arquivo fica um `Middleware`, recurso próprio do Traefik, que redireciona HTTP para HTTPS:

```yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: redirect-https
  namespace: maolabs
spec:
  redirectScheme:
    scheme: https
    permanent: true
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: maolabs-blog-ingress
  namespace: maolabs
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    traefik.ingress.kubernetes.io/router.middlewares: maolabs-redirect-https@kubernetescrd
spec:
  ingressClassName: traefik
  tls:
    - hosts:
        - blog.maolabs.com.br
      secretName: maolabs-blog-tls
  rules:
    - host: blog.maolabs.com.br
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: maolabs-blog-service
                port:
                  number: 80
```

O ponto que mais confunde quem está começando: **criar um Ingress não faz nada sozinho**. Alguém precisa ler essas regras e atender as conexões, e esse alguém é o Ingress Controller, instalado à parte. O `ingressClassName: traefik` diz qual controller deve cuidar deste Ingress. Sem controller, o `kubectl apply` funciona e nenhuma requisição chega.

O HTTPS segue a mesma lógica. O bloco `tls` só diz em qual Secret está o certificado. Quem pede o certificado ao Let's Encrypt e renova antes de vencer é o cert-manager, também instalado à parte. A anotação `cert-manager.io/cluster-issuer` aponta para um `ClusterIssuer`, o recurso que diz ao cert-manager de onde pedir os certificados.

O redirecionamento entra pela anotação `router.middlewares`, no formato `<namespace>-<nome>@kubernetescrd`. Fiz o redirecionamento por rota, e não para todo o tráfego HTTP, para não atrapalhar a validação do Let's Encrypt, que chega por HTTP.

No k3s, o Traefik já vem instalado como Ingress Controller, e a configuração dele fica num `HelmChartConfig` em `/var/lib/rancher/k3s/server/manifests/`. Ele é exposto por um Service do tipo `LoadBalancer`, e o ServiceLB, componente do próprio k3s, associa esse Service ao IP da VPS. É isso que faz as portas da máquina chegarem ao controller. Na nuvem, esse papel seria de um balanceador do provedor.

### O que fica fora dos YAMLs

Os três arquivos não contam a história toda. Fica de fora:

- **A infraestrutura do cluster:** a configuração do Traefik, o cert-manager e o `ClusterIssuer` do Let's Encrypt ficam fora do repositório e foram feitos uma vez, à parte.
- **Os valores reais dos Secrets:** a `APP_KEY` e o `ghcr-secret`, aplicados na mão na VPS.
- **O deploy em si:** o GitHub Actions constrói a imagem, envia para o GHCR e roda `kubectl rollout restart` no Deployment. Isso só traz a imagem nova porque a tag é `:latest`: com ela, o Kubernetes baixa a imagem de novo a cada Pod criado. Os manifestos não são reaplicados a cada push, então uma mudança no Ingress ou no Secret precisa de um `kubectl apply` manual.

A ordem para aplicar do zero é a dos arquivos: primeiro o `setup.yaml` (Namespace e Secret), depois o `app.yaml` (Deployment e Service) e por fim o `ingress.yaml`.

### Ingress e Gateway API

A própria documentação do Kubernetes hoje recomenda o Gateway API em vez do Ingress. O Gateway API é o sucessor: separa a entrada de tráfego (o `Gateway`) das regras de roteamento (as `HTTPRoute`), o que deixa cada equipe cuidar da sua parte. A API do Ingress foi congelada: continua estável e não vai ser removida, mas não recebe mais novidades. Além disso, o projeto ingress-nginx, o controller mais usado com Ingress e o que este blog usava, foi aposentado. A manutenção acabou em março de 2026, e desde então ele não recebe mais correções de segurança.

Minha leitura é que, para quem está começando, o Ingress ainda é a forma mais simples de entender como o tráfego entra no cluster, e quase todo material por aí usa ele. Mas, para um cluster novo, eu já começaria pelo Gateway API ou por um controller mantido. Aqui eu troquei o ingress-nginx pelo Traefik e mantive o Ingress, porque eram poucas regras e o Traefik já vinha com o k3s. O Traefik também entende o Gateway API, então dá para migrar depois sem trocar de controller.

### Referências

* **Kubernetes:** Namespaces (documentação). Disponível em: [https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
* **Kubernetes:** Secrets (documentação). Disponível em: [https://kubernetes.io/docs/concepts/configuration/secret/](https://kubernetes.io/docs/concepts/configuration/secret/)
* **Kubernetes:** Deployments (documentação). Disponível em: [https://kubernetes.io/docs/concepts/workloads/controllers/deployment/](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
* **Kubernetes:** Resource Management for Pods and Containers (documentação). Disponível em: [https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
* **Kubernetes:** Service (documentação). Disponível em: [https://kubernetes.io/docs/concepts/services-networking/service/](https://kubernetes.io/docs/concepts/services-networking/service/)
* **Kubernetes:** Ingress (documentação). Disponível em: [https://kubernetes.io/docs/concepts/services-networking/ingress/](https://kubernetes.io/docs/concepts/services-networking/ingress/)
* **Kubernetes:** Gateway API (documentação). Disponível em: [https://kubernetes.io/docs/concepts/services-networking/gateway/](https://kubernetes.io/docs/concepts/services-networking/gateway/)
* **Kubernetes Blog:** Ingress NGINX Retirement: What You Need to Know (11/11/2025). Disponível em: [https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/)
* **K3s:** Networking Services (documentação). Disponível em: [https://docs.k3s.io/networking/networking-services](https://docs.k3s.io/networking/networking-services)
* **Traefik:** Kubernetes Ingress (documentação). Disponível em: [https://doc.traefik.io/traefik/reference/routing-configuration/kubernetes/ingress/](https://doc.traefik.io/traefik/reference/routing-configuration/kubernetes/ingress/)
* **cert-manager:** Securing Ingress Resources (documentação). Disponível em: [https://cert-manager.io/docs/usage/ingress/](https://cert-manager.io/docs/usage/ingress/)
