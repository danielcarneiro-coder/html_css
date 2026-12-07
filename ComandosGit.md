# COMANDOS GIT

## CONFIGURANDO O AMBIENTE
   git config --global user.name "Daniel Moura Carneiro"
   git config --global user.email "danielcarneiro@dmcsystemsp.info"
   git config --list
   
## CONFIGURANDO A PASTA A ONDE FICA O PROJETO
   git init
   git status
   git add .
   git commit -m "Mensagem"

## CRIANDO O REPOSITÓRIO NO GITHUB
   - Entrar no site e criar um novo repositório
   - Depois de criado voltar na pasta do projeto e digite os seguintes comandos:

   git branch -M main
   git remote add origem git@github.com:danielcarneiro-coder/html_css.git
   git push -u origin main

## REUPERANDO O PROJETO
   git clone git@github.com:danielcarneiro-coder/html_css.git

## ALTERAÇÃO DO PROJETO DIRETO NO GITHUB
   Agora preciso trazer para minha máquina local.
   - git pull

## CRIANDO BRANCH
   - Verificvando as branchs existentes no projeto:
     git branch

   - Modificações e novas funcionalidades você deve usar o padrão recomendado.
     feat ou feature/descricao-da-modificacao
   - Correção de problemas:
     fix ou bugfix/descricao-do-problema
   - Modificação urgente na Main
     hotfix/descricao-do-problema

     VOU MODIFICAR
     git branch feat/aumenta-fonte-do-h1
     
     git branch

     - Entrando na branch
       git checkout feat/aumenta=fonte-do-titulo
    
    - Alterando o nome da branch
      git branch -m feat/aumenta-fonte-do-titulo

    - Enviando as alterações da branh feat/
      git add .
      git commit -m "Alterando o tamanho da fonte do título"

      git push --set-upstream origin feat/aumenta-fonte-do-h1

      git push origin

    - Agora depois do merge vamos voltar para main
      git checkout main
      
