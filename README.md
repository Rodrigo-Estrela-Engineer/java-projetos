# Design Patterns e Arquitetura de Software

## Sobre o projeto

Este repositório tem como objetivo desenvolver e demonstrar, por meio de implementações práticas em Java, conceitos fundamentais de Engenharia de Software, com foco em **Design Patterns, princípios de orientação a objetos e boas práticas de arquitetura**.

O projeto reúne diferentes experimentos e implementações que exploram soluções para problemas recorrentes no desenvolvimento de software, buscando melhorar a organização, a reutilização, a manutenção e a escalabilidade do código.

## Funcionalidades e conceitos implementados

### 1. Conexão com banco de dados

Implementação de uma estrutura de acesso a banco de dados utilizando o serviço **Neon**, com foco na organização e no encapsulamento das responsabilidades.

Principais conceitos aplicados:
- Conexão com banco de dados PostgreSQL hospedado no Neon.
- Encapsulamento da lógica de acesso ao banco de dados.
- Criação de Models para representação dos dados.
- Implementação de inversão de dependência para desacoplar a aplicação da implementação concreta de conexão.
- Organização do processo de inicialização da aplicação.

### 2. Design Patterns

Implementação prática de padrões de projeto para compreender como diferentes abordagens podem solucionar problemas de arquitetura e organização do código.

**Singleton**

Implementação do padrão Singleton, garantindo o controle da criação de instâncias de uma classe.

Também foi desenvolvida uma lógica de comparação entre diferentes instâncias, permitindo verificar o comportamento do padrão e a unicidade do objeto.

**Strategy**

Desenvolvimento de uma estrutura baseada em interfaces e classes concretas para representar diferentes comportamentos de um objeto.

A implementação utiliza:
- Interface para definição de comportamentos.
- Classes concretas para implementação de estratégias.
- Objeto Robô para demonstrar a utilização e a composição dos comportamentos.

Essa estrutura permite trabalhar com diferentes comportamentos sem concentrar todas as regras em uma única classe.

## Tecnologias utilizadas

- **Java:** linguagem principal de desenvolvimento.
- **Apache Maven:** gerenciamento de dependências e configuração do projeto.
- **PostgreSQL:** sistema de gerenciamento de banco de dados.
- **Neon:** serviço de banco de dados PostgreSQL em nuvem.
- **Git e GitHub:** controle de versão e gerenciamento do código-fonte.

## Organização e boas práticas

Durante o desenvolvimento, também foram aplicadas práticas relacionadas à organização e manutenção do repositório:

- Separação de responsabilidades entre classes.
- Encapsulamento de operações de acesso a dados.
- Inversão de dependência.
- Gerenciamento de dependências com Maven.
- Utilização de `.gitignore` para evitar o versionamento de arquivos temporários, executáveis e configurações sensíveis.
- Versionamento da configuração do projeto por meio do `pom.xml`.

## Objetivo acadêmico e profissional

O projeto funciona como um ambiente de experimentação e consolidação de conhecimentos adquiridos em Engenharia de Software e Engenharia da Computação.

Mais do que implementar funcionalidades isoladas, a proposta é compreender como decisões de arquitetura, padrões de projeto e princípios de programação orientada a objetos contribuem para a construção de sistemas mais organizados, flexíveis e sustentáveis.

---

**Status:** Em desenvolvimento.
