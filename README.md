# Exercício: Conversão de CSS para SASS 🚀

Este projeto faz parte do curso da EBAC e demonstra a conversão de uma estrutura de estilização tradicional em CSS para uma arquitetura profissional utilizando **SASS (Syntactically Awesome Style Sheets)**.

## 🛠️ Tecnologias Utilizadas
* **HTML5**
* **SASS / SCSS**
* **Node.js & NPM** (Gerenciamento de pacotes e automação)

## 📁 Estrutura do Projeto
O projeto segue o padrão de separação entre código fonte e código compilado:

* `source/`: Contém os arquivos fontes em SCSS.
    * `config/`: Módulos de configuração (`_variaveis.scss` e `_reset.scss`).
    * `main.scss`: Arquivo principal que importa os módulos.
* `build/`: Contém o CSS final compilado e pronto para o navegador.

## ⚙️ Como rodar o projeto
Para compilar o SASS e visualizar as alterações, siga os passos abaixo:

1. Instale as dependências:
   ```bash
   npm install
