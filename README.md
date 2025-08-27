# Pipeline_CI_CD-README.md-

Pipeline CI/CD para Build e Run de Imagem Docker com GitLab
Este projeto demonstra um pipeline de Integração Contínua (CI/CD) completo utilizando o GitLab. O objetivo é automatizar o processo de construção (build) de uma imagem Docker, enviá-la para o registro de contêineres do próprio GitLab e, em seguida, executá-la para verificar sua funcionalidade.

🚀 Sobre o Projeto
A automação de build e deploy é uma prática fundamental em DevOps para garantir agilidade, consistência e confiabilidade no ciclo de vida do desenvolvimento de software. Este pipeline serve como um modelo inicial para projetos que utilizam contêineres Docker, automatizando as seguintes etapas:

Build: Compila uma imagem Docker a partir de um Dockerfile.

Push: Envia a imagem construída para o GitLab Container Registry, garantindo que a versão da imagem esteja sempre associada ao código-fonte.

Run: Executa um contêiner a partir da imagem recém-criada para um teste simples de verificação.

🛠️ Estrutura do Projeto
O projeto é composto por dois arquivos principais na raiz do repositório:

Dockerfile: A "receita" para construir nossa imagem Docker. É um arquivo de texto que contém todos os comandos necessários para montar a imagem.

.gitlab-ci.yml: O arquivo de configuração do pipeline do GitLab. Ele define os estágios, os jobs, os scripts e as regras que o GitLab Runner deve seguir.

⚙️ Como o Pipeline Funciona
O pipeline é definido no arquivo .gitlab-ci.yml e é dividido em dois estágios sequenciais: build e run.

1. Estágio: build
Este estágio contém o job build_docker_image, que é responsável por criar e publicar a imagem.

Executor: Utiliza uma imagem docker:latest com o serviço docker:dind (Docker-in-Docker), o que permite executar comandos Docker dentro do ambiente de CI/CD.

Autenticação: O script primeiro se autentica no registro de contêineres do GitLab ($CI_REGISTRY) usando credenciais temporárias e seguras fornecidas pelo próprio GitLab ($CI_REGISTRY_USER e $CI_REGISTRY_PASSWORD).

Build & Push: Em seguida, ele constrói a imagem usando o comando docker build e a tagueia com o nome da branch ($CI_COMMIT_REF_SLUG). Finalmente, envia a imagem para o registro com docker push.

2. Estágio: run
Este estágio contém o job run_docker_image, que verifica se a imagem criada é funcional.

Executor: Este job utiliza a própria imagem que foi construída e enviada ao registro no estágio anterior (image: $IMAGE_TAG). O GitLab Runner automaticamente faz o "pull" da imagem antes de iniciar o job.

Execução: Ao iniciar o contêiner, o comando CMD definido no Dockerfile é executado. O script do job apenas adiciona uma mensagem de log para confirmar que o estágio está em execução.

📋 Pré-requisitos e Como Usar
Para replicar este projeto no seu próprio repositório GitLab, siga os passos abaixo:

Repositório GitLab: Crie um novo projeto no GitLab.

Container Registry: Navegue até Deploy > Container Registry no menu lateral do seu projeto e certifique-se de que ele está ativado.

GitLab Runner: Verifique se há um Runner ativo para o seu projeto em Settings > CI/CD > Runners. Para projetos na gitlab.com, os Runners compartilhados (shared runners) geralmente já estão disponíveis e são suficientes.

Adicione os Arquivos: Adicione os arquivos Dockerfile e .gitlab-ci.yml (disponibilizados neste projeto) à raiz do seu repositório.

Commit e Push: Faça o commit e o push dos arquivos para o seu repositório.

git clone https://seu-repositorio-gitlab.com/seu-usuario/seu-projeto.git
cd seu-projeto
# Adicione os arquivos Dockerfile e .gitlab-ci.yml
git add .
git commit -m "Adiciona pipeline inicial de build e run de imagem Docker"
git push origin main

Acompanhe o Pipeline: Assim que o push for concluído, um novo pipeline será iniciado automaticamente. Você pode acompanhar o progresso em tempo real em Build > Pipelines.

Feito por Lucas - TI.
