# Pesquisa sobre os Comandos do Git:

### Comandos Básicos do Git

- **Iniciar um Repositório Git**
  ```bash
  git init
  ```

- **Clonar um Repositório**
  ```bash
  git clone <URL>
  ```

- **Verificar o Status do Repositório**
  ```bash
  git status
  ```

- **Adicionar Arquivos para o Próximo Commit**
  ```bash
  git add <arquivo>
  ```
  Para adicionar todos os arquivos modificados:
  ```bash
  git add .
  ```

- **Fazer um Commit**
  ```bash
  git commit -m "Mensagem do commit"
  ```

- **Visualizar o Histórico de Commits**
  ```bash
  git log
  ```

- **Atualizar o Repositório Local com Alterações do Repositório Remoto**
  ```bash
  git pull
  ```

- **Enviar Alterações para o Repositório Remoto**
  ```bash
  git push
  ```

- **Criar uma Nova Branch**
  ```bash
  git branch <nome-da-branch>
  ```

- **Trocar para uma Branch Específica**
  ```bash
  git checkout <nome-da-branch>
  ```

- **Criar e Trocar para uma Nova Branch**
  ```bash
  git checkout -b <nome-da-branch>
  ```

- **Mesclar uma Branch na Branch Atual**
  ```bash
  git merge <nome-da-branch>
  ```

- **Excluir uma Branch**
  ```bash
  git branch -d <nome-da-branch>
  ```

- **Verificar o Histórico de Alterações em um Arquivo**
  ```bash
  git blame <arquivo>
  ```

- **Desfazer Alterações em um Arquivo**
  ```bash
  git checkout -- <arquivo>
  ```

- **Remover um Arquivo do Controle de Versão**
  ```bash
  git rm <arquivo>
  ```

- **Configurar o Nome do Usuário e o Email**
  ```bash
  git config --global user.name "Seu Nome"
  git config --global user.email "seuemail@examplo.com"
  ``