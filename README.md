# Gerenciador de Tempo de Serviço

Sistema web desenvolvido para calcular e gerenciar o tempo de serviço de funcionários, considerando diferentes regimes de contratação e suas respectivas regras de afastamento e faltas.

O projeto foi desenvolvido como parte de uma atividade de **Curricularização da Extensão**, na disciplina eletiva de Programação Web.

## Funcionalidades

- **Autenticação de usuários:** sistema de login com controle de sessão e níveis de acesso.
- **Controle de permissões:** diferenciação entre usuários administradores e usuários comuns.
- **Cadastro de funcionários:** registro de nome, profissão, salário e período de serviço.
- **Diferentes regimes de contratação:** suporte para funcionários CLT e autárquicos.
- **Cálculo de tempo de serviço:** cálculo automático do período trabalhado em dias.
- **Desconto de afastamentos e faltas:** considera diferentes categorias de ausências conforme o regime de contratação.
- **Visualização de dados:** apresentação do tempo de serviço dos funcionários por meio de gráficos de barras.
- **Persistência de dados:** armazenamento das informações em banco de dados MySQL.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| HTML5 | Estrutura das páginas |
| CSS3 | Estilização das interfaces |
| JavaScript | Interatividade e manipulação de elementos |
| PHP | Lógica de negócio e processamento no servidor |
| MySQL | Persistência e gerenciamento dos dados |
| Apache | Servidor web |
| XAMPP | Ambiente de desenvolvimento local |
| Google Charts | Geração de gráficos |

## Regras de cálculo

O sistema calcula o tempo de serviço considerando a diferença entre a data inicial e a data final do período informado.

O resultado é ajustado de acordo com as ausências cadastradas para cada regime:

- **CLT:** considera categorias específicas de faltas, licenças e afastamentos.
- **Autárquico:** aplica as categorias de ausências correspondentes ao regime estatutário.

O resultado é armazenado em dias e utilizado para a apresentação dos dados no gráfico.

## Estrutura do projeto

```text
GerenciadorTempoServico/
│
├── BancoDeDados.sql  # Estrutura e dados iniciais do banco
├── Main.php          # Página principal e lógica de gerenciamento
├── conecta.php       # Configuração da conexão com o banco
├── login.php         # Autenticação de usuários
├── logout.php        # Encerramento da sessão
└── README.md
```

## Como executar o projeto

### Pré-requisitos

- XAMPP instalado.
- PHP 8.2 ou superior.
- MySQL ou MariaDB.
- Navegador web.

### 1. Clonar o repositório

```bash
git clone https://github.com/Hannover22/GerenciadorTempoServico.git
```

### 2. Configurar o ambiente

Copie a pasta do projeto para o diretório `htdocs` do XAMPP.

### 3. Configurar o banco de dados

1. Inicie os serviços Apache e MySQL pelo XAMPP.
2. Acesse o phpMyAdmin.
3. Importe o arquivo `BancoDeDados.sql`.
4. Verifique as configurações de conexão no arquivo `conecta.php`.

### 4. Executar a aplicação

Com os serviços iniciados, acesse:

```text
http://localhost/GerenciadorTempoServico/login.php
```

## Objetivo do projeto

Desenvolver uma aplicação web capaz de auxiliar no gerenciamento e cálculo do tempo de serviço de funcionários, aplicando conhecimentos de desenvolvimento web, integração com banco de dados, autenticação de usuários e regras de negócio em PHP.

## Autores

**Gabriel Caramori **


**Raul Marques Serrano **


**Victor Sacramento**

GitHub: [Hannover22](https://github.com/Hannover22)
        [RaulSerrano](https://github.com/raulmarquesserrano)
        [VictorSacramento](https://github.com/VictorSacramento)
