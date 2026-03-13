🚀 CRUD App API

Uma API RESTful completa e robusta desenvolvida para o gerenciamento seguro de dados. Este projeto foi estruturado utilizando princípios de Clean Architecture para garantir que a aplicação seja escalável, testável e de fácil manutenção a longo prazo.
💻 Sobre o Projeto

O objetivo principal deste projeto é fornecer uma interface de backend confiável para operações de CRUD (Create, Read, Update e Delete). A API foca na segurança das requisições e na manipulação eficiente de entidades em um banco de dados relacional.
🛠️ Tecnologias Utilizadas

    Runtime: Node.js.

    Linguagem: TypeScript para tipagem estática e maior segurança no desenvolvimento.

    Banco de Dados: SQL (Relacional) para persistência de dados estruturada.

    Arquitetura: Clean Architecture (Separação de responsabilidades em camadas).

✨ Funcionalidades

    Operações CRUD Completas: Controle seguro de criação, leitura, atualização e deleção de registros.

    Arquitetura Desacoplada: Implementação baseada em camadas (Usecases, Entities, Repositories), facilitando a troca de tecnologias ou adição de novas funcionalidades sem afetar o núcleo do negócio.

    Segurança e Validação: Tratamento rigoroso das entradas de dados para garantir a integridade do sistema.

    API RESTful: Endpoints bem estruturados seguindo os padrões e métodos HTTP.

⚙️ Como Executar

    Clone o repositório:
    Bash

    git clone https://github.com/GustavoEdsonDev/crud-app.git

    Instale as dependências:
    Bash

    npm install

    Configure o banco de dados:

        Certifique-se de configurar suas variáveis de ambiente para a conexão SQL.

    Inicie o servidor:
    Bash

    npm run start:dev
