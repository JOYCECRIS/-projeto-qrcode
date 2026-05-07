Esse código em JavaScript utiliza o Node.js para criar uma aplicação interativa no terminal, permitindo ao usuário escolher entre gerar um QR Code ou criar uma senha aleatória.

### Descrição do que foi feito

* Foi importada a biblioteca `prompt`, responsável por capturar entradas do usuário via terminal.
* Também foi importado um esquema de perguntas chamado `promptSchemaMain`, que define as opções exibidas ao usuário.
* O sistema possui dois serviços separados:

  * `createQRCode()` → responsável pela criação de QR Codes.
  * `createPassword()` → responsável pela geração de senhas.

### Funcionamento do sistema

1. A função principal `main()` é executada.
2. O método `prompt.get()` exibe as opções definidas no schema.
3. O usuário escolhe uma opção:

   * Se escolher `1`, o sistema executa a função de geração de QR Code.
   * Se escolher `2`, o sistema executa a função de geração de senha.
4. O `prompt.start()` inicia a captura de dados no terminal.

### Objetivo do projeto

O projeto foi estruturado de forma modular, separando responsabilidades em diferentes arquivos e serviços, facilitando manutenção, reutilização e organização do código.

### Tecnologias utilizadas

* Node.js
* Biblioteca `prompt`
* JavaScript ES Modules (`import/export`)

### Estrutura aplicada

O código segue uma arquitetura simples baseada em:

* Entrada do usuário
* Controle de fluxo principal
* Serviços independentes para cada funcionalidade

Isso torna o sistema escalável para adicionar novas funcionalidades futuramente.
