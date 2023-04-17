> ❗ Mantenha a integridade do projeto seguindo o padrão adotado
> <br>
> 🐫 CODE STYLE : camelCase

**Para contribuir com o projeto, você precisa seguir essas etapas:**

1. Clone esse repositório
2. Crie uma branch com o nome informado no cartão do Trello (Caso você não seja membro use um nome descritivo para a sua branch):

```
git checkout -b <nomeDaBranch>
```

3. Baixe os pacotes para o funcionamento do programa, usando:

```
npm i
```

4. Faça suas alterações e crie o commit seguindo o padrão:

```
git commit -m '<tipoDoCommit>:<mensagemDoCommit>'
```

> A mensagem do seu commit deve conter um desses tipos:
>
> - chore: message | quando é uma atualização de código
> - test: message | quando é criação de teste
> - feat: message | quando é criação de feature
> - fix: message | quando for correção de bug
> - doc: message | quando for alguma ação relacionada a documentação

```
OBS: Caso o Husky não permita que você complete seu commit, verifique o erro que o gerenciador reportou e os resolva. Repita o processo de criação do commit
```
> PS: Tenha certeza que o prettier está configurado como formatador de documentos default. Caso não esteja, você deve formatar o documento manualmente ou seguir esse tutorial para adicioná-lo como default: [How to make "Prettier" the default formatter in VS Code?](https://stackoverflow.com/questions/63954584/how-to-make-prettier-the-default-formatter-in-vs-code)

5. Dê push nos seus commits:

   a. Caso seja o primeiro push:

   ```
   git push --set-upstream origin <nomeDaBranchCriada>
   ```

   b. Se não :

   ```
   git push
   ```

6. Crie o Pull Request com um reviewer e escreva uma descrição breve e clara, informando o que você está fazendo ou fez.

   a. Se ainda estiver trabalhando na branch, coloque a label: `WIP`

   b. Se já tiver finalizado, coloque a label: `Code Review`

> OBS: Todas as PRs criadas devem usar a develop como base, a branch main hospeda o ambiente de produção do projeto. Ela é protegida e você não conseguirá mergear sua branch a ela.
> <br>

> ❗Sempre use a develop como base.