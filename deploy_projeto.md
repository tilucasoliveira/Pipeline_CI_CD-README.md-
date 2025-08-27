Visão Geral do Projeto
Este projeto visa estabelecer um pipeline de deploy automatizado para uma aplicação Node.js, abordando dois cenários distintos:

Cenário 1: Deploy da aplicação em um container Docker.

Cenário 2: Deploy da aplicação em um cluster Kubernetes na nuvem, utilizando o Google Cloud Platform (GCP).

O objetivo é criar um fluxo de trabalho que, a partir de diferentes branches no repositório de código, realize o deploy da aplicação de forma automatizada e segura.

Ferramentas e Tecnologias
Para a construção deste pipeline, utilizaremos as seguintes ferramentas e tecnologias:

Node.js: Ambiente de execução para a aplicação.

Docker: Para a criação e gerenciamento de containers.

Kubernetes (K8s): Para orquestração de containers em um cluster.

Google Cloud Platform (GCP): Provedor de nuvem para hospedar o cluster Kubernetes.

Git: Para controle de versão do código-fonte.

Ferramenta de CI/CD: Como Jenkins, GitLab CI/CD, ou Google Cloud Build para automatizar o pipeline.

Cenário 1: Deploy com Docker
Neste cenário, o objetivo é empacotar a aplicação Node.js em uma imagem Docker e executá-la como um container.

Passos:

Dockerfile: Crie um Dockerfile na raiz do seu projeto Node.js. Este arquivo conterá as instruções para construir a imagem Docker da sua aplicação.

# Use uma imagem base do Node.js
FROM node:18

# Crie o diretório da aplicação
WORKDIR /usr/src/app

# Copie os arquivos de dependências
COPY package*.json ./

# Instale as dependências
RUN npm install

# Copie o código da aplicação
COPY . .

# Exponha a porta que a aplicação irá rodar
EXPOSE 3000

# Comando para iniciar a aplicação
CMD [ "node", "server.js" ]

Construção da Imagem: Utilize o comando docker build para criar a imagem a partir do Dockerfile.

docker build -t minha-app-node .

Execução do Container: Após a construção da imagem, execute um container com o comando docker run.

docker run -p 3000:3000 -d minha-app-node

Automação com CI/CD:

Configure sua ferramenta de CI/CD para monitorar o repositório Git.

Crie um job que, a cada push para a branch de desenvolvimento (por exemplo, develop), execute os comandos docker build e docker push para um registro de containers (como o Docker Hub ou o Google Container Registry).

Em um ambiente de produção, um segundo job pode ser acionado por um push para a branch principal (main), que fará o docker pull da imagem mais recente e reiniciará o container.

Cenário 2: Deploy com Kubernetes no GCP
Este cenário expande o anterior, orquestrando os containers Docker em um cluster Kubernetes gerenciado pelo Google Kubernetes Engine (GKE) no GCP.

Passos:

Criação do Cluster GKE:

Acesse o console do GCP e crie um novo cluster no Kubernetes Engine.

Configure o número de nós, tipo de máquina e outras configurações conforme a necessidade da sua aplicação.

Arquivos de Manifestos Kubernetes: Crie os arquivos de configuração do Kubernetes (manifestos YAML) para definir os recursos da sua aplicação.

deployment.yaml: Define o deployment da sua aplicação, incluindo a imagem Docker a ser utilizada, o número de réplicas e a estratégia de atualização.

apiVersion: apps/v1
kind: Deployment
metadata:
  name: minha-app-node
spec:
  replicas: 3
  selector:
    matchLabels:
      app: minha-app-node
  template:
    metadata:
      labels:
        app: minha-app-node
    spec:
      containers:
      - name: minha-app-node
        image: gcr.io/seu-projeto-gcp/minha-app-node:latest
        ports:
        - containerPort: 3000

service.yaml: Expõe o deployment para a internet através de um Service do tipo LoadBalancer.

apiVersion: v1
kind: Service
metadata:
  name: minha-app-node-service
spec:
  selector:
    app: minha-app-node
  ports:
    - protocol: TCP
      port: 80
      targetPort: 3000
  type: LoadBalancer

Automação com CI/CD (Google Cloud Build):

Crie um arquivo cloudbuild.yaml na raiz do seu projeto.

Branch de Desenvolvimento (develop):

Configure um gatilho no Cloud Build para esta branch.

O pipeline irá construir a imagem Docker, tagueá-la com o ID do commit e enviá-la para o Google Container Registry (GCR).

Branch de Produção (main):

Configure um gatilho para esta branch.

O pipeline irá:

Construir e enviar a imagem Docker para o GCR com a tag latest.

Autenticar-se no cluster GKE.

Aplicar os manifestos Kubernetes (deployment.yaml e service.yaml) usando kubectl apply -f ..

Exemplo de cloudbuild.yaml:

steps:
# Build the container image
- name: 'gcr.io/cloud-builders/docker'
  args: ['build', '-t', 'gcr.io/$PROJECT_ID/minha-app-node:$COMMIT_SHA', '.']
# Push the container image to Container Registry
- name: 'gcr.io/cloud-builders/docker'
  args: ['push', 'gcr.io/$PROJECT_ID/minha-app-node:$COMMIT_SHA']
# Deploy to Kubernetes
- name: 'gcr.io/cloud-builders/gke-deploy'
  args:
  - run
  - --filename=deployment.yaml
  - --image=gcr.io/$PROJECT_ID/minha-app-node:$COMMIT_SHA
  - --location=sua-zona-gke
  - --cluster=seu-cluster-gke
images:
- 'gcr.io/$PROJECT_ID/minha-app-node:$COMMIT_SHA'

Conclusão
Com este pipeline, você terá um processo de deploy robusto e automatizado. O uso de branches distintas para diferentes ambientes (desenvolvimento e produção) garante que as alterações sejam testadas antes de serem liberadas para os usuários finais. A combinação de Docker e Kubernetes oferece escalabilidade, resiliência e portabilidade para sua aplicação Node.js.
