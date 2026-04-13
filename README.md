# 🐾 Adopet Console Application

Uma aplicação de interface de linha de comando (CLI) desenvolvida em Java para gerenciar e integrar dados de abrigos e pets. O sistema consome uma API RESTful para realizar listagens, cadastros e importações em lote de animais através de arquivos CSV.

Este projeto é um excelente exemplo de **Refatoração, Clean Code e aplicação de Design Patterns** no ecossistema Java.

## 🎯 Intenção do Projeto

O objetivo principal desta aplicação é fornecer uma ferramenta de terminal simples e eficiente para os administradores do sistema Adopet. Através dela, é possível:
- Listar abrigos cadastrados na plataforma.
- Cadastrar rapidamente um novo abrigo.
- Visualizar todos os pets pertencentes a um abrigo específico.
- **[Feature]** Realizar a importação em lote de pets para um abrigo através da leitura de arquivos `.csv`.

## 🛠️ O Processo de Refatoração (Antes vs. Depois)

Este repositório destaca a evolução de um código puramente procedural para uma arquitetura escalável e orientada a objetos.

**O Cenário Inicial:**
A primeira versão do sistema possuía todos os comportamentos (I/O do console, requisições HTTP, conversão de JSON e regras de negócio) acoplados em um único método `main` gigantesco com mais de 150 linhas e uma cadeia complexa de `if-else`. O código violava princípios básicos de design de software, dificultando a manutenção e a criação de testes automatizados.

**As Melhorias Aplicadas:**
Para resolver os problemas de acoplamento e baixa coesão, a aplicação passou por uma refatoração profunda focada em **Boas Práticas e Princípios SOLID**:

1. **Design Pattern Command:** A lógica da estrutura de decisão do menu foi substituída pelo Padrão Command. Cada ação do usuário (Listar, Cadastrar, Importar) foi isolada em sua própria classe (ex: `ListarAbrigoCommand`, `ImportarPetsCommand`), implementando uma interface comum. Isso atende ao **Open/Closed Principle (OCP)**, permitindo que novos comandos sejam adicionados no futuro sem modificar a classe principal.
2. **Single Responsibility Principle (SRP):** As responsabilidades foram separadas.
    - A classe `AdopetConsoleApplication` agora se preocupa apenas em iniciar o sistema e capturar a opção do usuário usando *Switch Expressions* (Java 14+).
    - Classes de **Serviço** (`AbrigoService`, `PetService`) foram criadas para lidar com as regras de negócio.
    - A infraestrutura de rede foi isolada em um configurador de cliente HTTP (`ClientHttpConfiguration`).
3. **Modelagem de Domínio:** Foram criadas classes de domínio (`Abrigo`, `Pet`) para representar as entidades, abandonando a manipulação direta e frágil de objetos JSON puros em toda a aplicação.
4. **Legibilidade e Clean Code:** Extração de métodos (como o `exibeMenu()`) e redução drástica da complexidade ciclomática.

## ⚙️ Funcionalidades

1. **Listar abrigos cadastrados** - Realiza um `GET` na API e exibe o ID e Nome dos abrigos.
2. **Cadastrar novo abrigo** - Recebe dados via console e realiza um `POST` na API.
3. **Listar pets do abrigo** - Busca e exibe os dados dos animais de um abrigo específico buscando por ID ou Nome.
4. **Importar pets do abrigo** - Lê um arquivo `.csv` local, faz o parse das linhas e envia requisições `POST` em lote para a API de forma automatizada.

## 💻 Tecnologias Utilizadas

- **Java (JDK 14+)**: Linguagem principal, utilizando recursos modernos como *Switch Expressions*.
- **java.net.http.HttpClient**: API nativa do Java para requisições HTTP assíncronas e síncronas.
- **Google Gson**: Biblioteca para serialização e desserialização de objetos Java para JSON.
- **Maven**: Gerenciador de dependências e build do projeto.
- **JUnit / Mockito**: Para testes automatizados das regras de negócio isoladas (arquitetura nova).

## 🚀 Como Executar

1. Certifique-se de ter o **Java 17+** e o **Maven** instalados em sua máquina.
2. Clone este repositório:
   ```bash
   git clone [https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git](https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git)
   ```
3. A aplicação CLI depende da API RESTful do Adopet rodando localmente na porta `8080`. Certifique-se de que a API (backend) esteja em execução.
4. Navegue até a pasta do projeto e compile com o Maven:
   ```bash
   mvn clean install
   ```
5. Execute a classe principal `br.com.alura.AdopetConsoleApplication`.

---
*Projeto desenvolvido para fins de estudo e aplicação de Boas Práticas em Java.*