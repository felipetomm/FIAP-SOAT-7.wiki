## Descrição
Para esta fase, tivemos os seguintes itens a serem entregues:
1. Fakecheckout para processar o pagamento do pedido;
2. Migração da aplicação para Kubernetes;
3. Collection do Postman com todos os endpoints da aplicação;
4. Vídeo demonstrando a arquitetura e o projeto desenvolvido.


### Entregável 1
Foi realizada a implementação de um `fakecheckout`, o qual é responsável por criar uma ordem de cobrança ao criar o pedido. Posteriormente, esta ordem de cobrança deve/pode ser atualizada através da sua controller.

### Entregável 2
A migração para utilização do Kubernetes foi realizada e todos seus arquivos estão localizados no diretório [k8s do projeto](https://github.com/felipetomm/FIAP-SOAT-7/tree/main/k8s).

Abaixo segue o desenho da infraestrutura utilizando Kubernetes, a qual apresenta todas as ligações entre os componentes, bem como todos os recursos utilizados do Kubernetes (pods, svc, deploy, secrets, volumes, etc):  
![image](https://github.com/felipetomm/FIAP-SOAT-7/blob/main/FIAP-Fase2-k8s-infra.drawio.png)

Caso deseje executar esta estrutura em sua máquina, você deve instalar e configura o `minikube`. Este software permite que um cluster Kubernetes seja executado localmente em sua máquina para fins de testes/validações. Para uma orientação mais precisa, consulte a documentação do Minikube [aqui](https://minikube.sigs.k8s.io/docs/start/?arch=%2Flinux%2Fx86-64%2Fstable%2Fbinary+download).

Além do Minikube, você deve ter configurado também o comando `kubectl` e claro, o Docker.

Após instalado, basta entrar no diretório principal do projeto e executar o script shell [deploy-infra-minikube-k8s.sh](https://github.com/felipetomm/FIAP-SOAT-7/blob/main/deploy-infra-minikube-k8s.sh). Este é um script para ser executado em um ambiente Linux. Caso não esteja no Linux, acesse este script e execute os comandos de acordo com o seu sistema operacional.

Após executado, você verá em seu terminal um endereço HTTP. Este é o endereço para acesso à API. Ao abrir este endereço, uma mensagem já será exibida. Após isso, você já pode acessar o swagger adicionando o caminho `/swagger` ao final deste endereço.

### Entregável 3  
Uma collection do Postman está disponibilizada no diretório: [postman](https://github.com/felipetomm/FIAP-SOAT-7/tree/main/postman)

### Entregável 4  
Vídeo de demonstração da aplicação:
- https://youtu.be/5YBPAYW87Iw