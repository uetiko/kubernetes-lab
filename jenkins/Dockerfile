FROM jenkins/jenkins:lts-jdk17

USER root

RUN apt-get update && apt-get install -y \
    lsb-release \
    curl \
    git \
    ca-certificates \
  && rm -rf /var/lib/apt/lists/*

ARG KUBECTL_VERSION=v1.30.0
RUN curl -LO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl" \
  && install -m 0755 kubectl /usr/local/bin/kubectl \
  && rm kubectl

USER jenkins

# Plugins recomendados para tu escenario
# - Pipelines modernos (workflow-aggregator)
# - Git + GitHub
# - Credenciales
# - Kubernetes agents
# - Docker en pipelines
# - Utilidades de logs y control
RUN jenkins-plugin-cli --plugins \
    workflow-aggregator \
    git \
    git-client \
    ssh-credentials \
    credentials-binding \
    kubernetes \
    kubernetes-credentials-provider \
    docker-workflow \
    github \
    github-branch-source \
    cloudbees-folder \
    ansicolor \
    timestamper \
    build-timeout

EXPOSE 8080 50000
