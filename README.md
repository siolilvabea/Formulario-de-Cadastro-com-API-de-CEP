# Formulário de Cadastro com Busca de CEP!

Este é um projeto simples de um formulário de cadastro de usuários feito em HTML, CSS e JavaScript. O principal objetivo desta aplicação é consumir uma API externa (ViaCEP) para preencher automaticamente os campos de endereço assim que o usuário digitar um CEP válido.

## Funcionalidades

* Campos para coleta de dados pessoais (Nome, Sobrenome, RG, CPF, etc).
* Validação básica do campo de CEP (aceita apenas 8 números).
* Preenchimento automático de Rua, Bairro, Cidade, Estado, Região e DDD usando a API do ViaCEP.
* Tratamento de erro caso o usuário digite um CEP que não existe.
* Interface simples e direta.

## Tecnologias Utilizadas

* **HTML**: Estruturação do formulário.
* **CSS**: Estilização básica para organizar os elementos na tela.
* **JavaScript**: Lógica de validação e comunicação assíncrona (usando `async/await` e `fetch`).
* **API ViaCEP**: Para realizar a busca do endereço completo a partir do CEP (https://viacep.com.br/).

## Como testar o projeto

1. Baixe os arquivos do projeto ou faça o clone do repositório.
2. Não é necessário instalar nada. Apenas abra o arquivo `index.html` em qualquer navegador (Chrome, Edge, Firefox, etc).
3. Preencha o formulário e, no campo de CEP, digite um número válido (ex: 01001000) para ver o preenchimento automático funcionando.

---
Projeto desenvolvido como atividade prática.
