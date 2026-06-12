    ### exemplo de  esteira ci-cd  Jenkins: A Estrutura do Pipeline sugerida:
Esteira 1: API Java (Foco em Qualidade e Cloud-Native)
Se o repositório sofrer um push, o Jenkins (ou Codefresh) dispara o seguinte fluxo:
Build & Test: Compilação com Maven/Gradle e execução de testes unitários.
Análise de Qualidade: Envio dos relatórios para o SonarQube para checar Quality Gates (cobertura de testes, segurança, bugs). Se falhar, o pipeline quebra aqui.
Containerização: Docker build da imagem da aplicação.
Deploy (Ambiente de Teste/HML): O Rancher gerencia o cluster Kubernetes (EKS na AWS) e atualiza o pod da aplicação usando a nova imagem do Docker.
(Cenário Tradicional): Se o deploy for em servidores fixos AWS EC2 com WildFly/WebSphere, o UrbanCode Deploy (UCD) é chamado via API para orquestrar o deploy seguro (Canary ou Blue/Green).# exemplo-pipeline-jenkins
