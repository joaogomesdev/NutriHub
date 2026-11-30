# 🥗 NutriHub

> **Plataforma para organização e acompanhamento de rotinas alimentares**

## 🚀 Acesse a plataforma

**Link de acesso:** [nutrihub-ashen.vercel.app](https://nutrihub-ashen.vercel.app/)

### Como começar a utilizar

1. Acesse a plataforma pelo link acima.
2. Crie sua conta preenchendo os dados solicitados.
3. Realize o questionário inicial com suas informações.
4. Após concluir o cadastro, acesse o dashboard.
5. Explore as funcionalidades disponíveis para organizar e acompanhar sua rotina alimentar.

> **Dica:** utilize os dados informados no cadastro para realizar seus próximos acessos à plataforma.

---

## 📌 1. Informações do Projeto

### 🏫 Instituição

| Informação | Dados |
|---|---|
| **Faculdade/Universidade** | `UNDB` |
| **Curso** | `Engenharia de Software` |
| **Disciplina** | `Programação Orientada a Objetos` |
| **Professor(a)** | `Rondineli Seba` |
| **Turma/Sala** | `ESBN04` |
| **Período/Semestre** | `4° Período` |

### 👥 Equipe

| Integrante | Função no projeto | Responsabilidades |
|---|---|---|
| `João Lucas Gomes` | `Tech Lead` | Coordena as decisões técnicas e a organização do desenvolvimento. |
| `João Lucas Gomes` | `DevOps` | Gerencia versionamento, ambientes, integração e infraestrutura do projeto. |
| `Lucas Saldanha` | `Front End` | Desenvolve a interface e a experiência visual do usuário. |
| `Asafe Silva` | `Back End` | Desenvolve a lógica do sistema e a comunicação com o banco de dados. |
| `Jaylon Coelho` | `QA` | Testa o sistema e identifica erros e problemas. |

### 📋 Identificação

| Informação | Dados |
|---|---|
| **Nome do projeto** | NutriHub |
| **Versão** | 1.1 |
| **Data de início** | `25/09/2026` |

---

# 💡 2. Ideia do Projeto

O **NutriHub** é uma aplicação destinada a auxiliar usuários na organização e no acompanhamento de suas rotinas alimentares.

A plataforma permite que o usuário crie uma conta, responda a um questionário inicial com informações relacionadas à sua rotina e aos seus objetivos alimentares e tenha acesso a recursos de acompanhamento.

O sistema conta com um **dashboard**, no qual o usuário pode visualizar informações relacionadas à sua rotina alimentar, acompanhar seu progresso e consultar seu plano alimentar.

O objetivo é centralizar informações importantes em um único ambiente digital, facilitando a organização e o acompanhamento dos hábitos alimentares.

---

# 👤 3. Cliente / Público-Alvo

O NutriHub é destinado principalmente a:

> **Pessoas que desejam organizar, acompanhar e melhorar sua rotina alimentar por meio de uma plataforma digital.**

O projeto será direcionado ao usuário final, não sendo prevista, nesta versão, uma interface específica para nutricionistas.

### Público-alvo

| Público | Necessidade |
|---|---|
| Pessoas que desejam organizar sua alimentação | Centralizar informações e rotina |
| Pessoas que desejam acompanhar seu progresso | Visualizar evolução e histórico |
| Pessoas que possuem dificuldade em manter uma rotina | Receber organização e acompanhamento |
| Usuários interessados em tecnologia aplicada à alimentação | Utilizar uma plataforma digital |

---

# ❗ 4. Problema que o Projeto Resolve

Muitas pessoas possuem dificuldade em manter uma rotina alimentar organizada e acompanhar seu progresso ao longo do tempo.

Informações relacionadas a refeições, metas, rotina e evolução podem ficar dispersas, dificultando o acompanhamento diário e a manutenção da organização.

O NutriHub busca solucionar esse problema ao centralizar essas informações em uma única plataforma.

### Problema → Solução

```mermaid
flowchart LR
    A["Rotina alimentar desorganizada"] --> B["Dificuldade de acompanhamento"]
    B --> C["Informações dispersas"]
    C --> D["NutriHub"]
    D --> E["Plano alimentar"]
    D --> F["Dashboard"]
    D --> G["Acompanhamento do progresso"]
```

---

# ⚙️ 5. Funcionamento do Sistema

O funcionamento do NutriHub será baseado no seguinte fluxo:

```mermaid
flowchart TD
    A["Usuário inicia o NutriHub"] --> B{"Possui uma conta?"}

    B -- "Não" --> C["Criar conta"]
    C --> D["Responder questionário inicial"]

    B -- "Sim" --> E["Realizar login"]

    D --> F["Processamento das informações"]
    E --> G["Acessar plataforma"]

    F --> H["Disponibilização das informações do usuário"]
    G --> I["Dashboard"]
    H --> I

    I --> J["Acompanhar rotina"]
    I --> K["Visualizar progresso"]
    I --> L["Consultar plano alimentar"]
```

### Jornada do usuário

1. O usuário inicia o NutriHub.
2. Cria uma conta ou realiza login.
3. Caso seja um novo usuário, responde ao questionário inicial.
4. As informações fornecidas são processadas pelo sistema.
5. O usuário acessa seu dashboard.
6. O usuário acompanha sua rotina e seu progresso.
7. O usuário consulta as informações relacionadas ao seu plano alimentar.

---

# 🏗️ 6. Arquitetura do Projeto

O NutriHub utiliza uma arquitetura composta por **frontend, backend e banco de dados**.

```mermaid
flowchart TD
    U["👤 Usuário"] --> F["🖥️ Frontend<br/>HTML + CSS + JavaScript"]

    F --> API["🔌 API<br/>Python + FastAPI"]

    API --> DB["🗄️ MySQL"]

    DB --> API
    API --> F
```

### Componentes da arquitetura

| Componente | Tecnologia | Responsabilidade |
|---|---|---|
| Frontend | HTML, CSS e JavaScript | Interface utilizada pelo usuário |
| Backend | Python + FastAPI | Regras do sistema e comunicação entre os componentes |
| Banco de dados | MySQL | Armazenamento dos dados |
| Versionamento | Git + GitHub | Controle de versões e colaboração |

### Comunicação entre os componentes

```mermaid
sequenceDiagram
    participant U as Usuário
    participant F as Frontend
    participant A as FastAPI
    participant DB as MySQL

    U->>F: Interage com a aplicação
    F->>A: Envia requisição
    A->>DB: Consulta ou atualiza dados
    DB-->>A: Retorna informações
    A-->>F: Envia resposta
    F-->>U: Exibe informações
```

---

# 💻 7. Tecnologias e Linguagens

| Área | Tecnologia | Utilização |
|---|---|---|
| Estrutura | HTML | Estrutura da interface |
| Estilização | CSS | Aparência e estilização |
| Linguagem | JavaScript | Lógica e interações do frontend |
| Linguagem | Python | Desenvolvimento da lógica do servidor |
| Framework | FastAPI | Criação e gerenciamento da API |
| Banco de dados | MySQL | Armazenamento dos dados |
| Versionamento | Git | Controle de versões |
| Colaboração | GitHub | Trabalho em equipe e gerenciamento do código |

---

# 🗄️ 8. Banco de Dados

O **MySQL** será utilizado como sistema de gerenciamento do banco de dados do NutriHub.

Ele será responsável por armazenar e organizar as informações necessárias para o funcionamento da aplicação.

### Entidades previstas

| Entidade | Responsabilidade |
|---|---|
| Usuário | Dados da conta e perfil |
| Questionário | Informações fornecidas pelo usuário no cadastro |
| Plano Alimentar | Dados relacionados ao plano do usuário |
| Rotina | Atividades e informações da rotina alimentar |
| Progresso | Registro da evolução do usuário |

> **Observação:** essas entidades representam uma proposta inicial. A estrutura definitiva do banco de dados será definida durante o desenvolvimento do projeto.

### Relação simplificada

```mermaid
erDiagram
    USUARIO ||--|| QUESTIONARIO : responde
    USUARIO ||--o{ PLANO_ALIMENTAR : possui
    USUARIO ||--o{ ROTINA : acompanha
    USUARIO ||--o{ PROGRESSO : registra
```

---

# 🔌 9. Integrações e APIs

A principal API do NutriHub será desenvolvida utilizando **FastAPI e Python**.

Ela funcionará como intermediária entre o frontend e o banco de dados, recebendo solicitações da aplicação, processando informações e retornando respostas ao usuário.

```mermaid
flowchart LR
    F["Frontend<br/>HTML + CSS + JavaScript"] --> API["FastAPI"]
    API --> DB["MySQL"]
    DB --> API
    API --> F
```

### Responsabilidades da API

| Comunicação | Responsabilidade |
|---|---|
| Frontend → FastAPI | Enviar informações e solicitações do usuário |
| FastAPI → MySQL | Consultar e armazenar dados |
| FastAPI → Frontend | Retornar informações para a interface |

### Exemplos iniciais de endpoints

```text
POST /login
POST /usuarios
GET  /perfil
POST /questionario
GET  /rotina
GET  /progresso
```

> Os endpoints apresentados são exemplos iniciais e poderão ser alterados conforme a evolução da aplicação.

---

# 📁 10. Estrutura do Projeto

A organização atual do repositório está dividida nas seguintes pastas e arquivos:

```text
NutriHub/
│
├── .vscode/                   # Configurações do ambiente de desenvolvimento
│
├── BACK/                      # Arquivos do backend
│   └── app/                   # Aplicação backend
│
├── BD/                        # Arquivos relacionados ao banco de dados
│
├── DOCS/                      # Documentação do projeto
│
├── FRONT/                     # Arquivos do frontend
│
├── QA/                        # Arquivos relacionados aos testes e qualidade
│
├── .gitignore                 # Arquivos ignorados pelo Git
├── README.md                  # Documentação principal
├── migrar_relacionamento.py   # Script de migração de relacionamento
└── requirements.txt           # Dependências Python
```

### Organização das principais pastas

| Pasta/arquivo | Função |
|---|---|
| `.vscode/` | Configurações do ambiente de desenvolvimento |
| `BACK/` | Organização dos arquivos do backend |
| `BACK/app/` | Aplicação backend |
| `BD/` | Arquivos relacionados ao banco de dados |
| `DOCS/` | Documentação técnica e acadêmica |
| `FRONT/` | Arquivos da interface do usuário |
| `QA/` | Materiais relacionados à qualidade e aos testes |
| `.gitignore` | Arquivos que não devem ser enviados ao Git |
| `README.md` | Documentação principal do projeto |
| `migrar_relacionamento.py` | Script de migração de relacionamento |
| `requirements.txt` | Dependências Python do projeto |

---

# 🎯 11. Objetivos do Projeto

## Objetivo Geral

Desenvolver o **NutriHub**, uma aplicação destinada a auxiliar usuários na organização e no acompanhamento de suas rotinas alimentares, oferecendo um ambiente centralizado para visualização do plano alimentar, acompanhamento do progresso e gerenciamento de informações relacionadas à alimentação.

## Objetivos Específicos

* Permitir que o usuário crie e gerencie sua conta.
* Coletar informações do usuário por meio de um questionário inicial.
* Disponibilizar informações relacionadas à rotina alimentar do usuário.
* Disponibilizar um dashboard para acompanhamento da rotina e do progresso.
* Permitir o registro e acompanhamento das atividades relacionadas à alimentação.
* Armazenar e organizar os dados do usuário de forma estruturada.
* Integrar frontend, backend e banco de dados.
* Aplicar conceitos de desenvolvimento de software, APIs, banco de dados, versionamento e trabalho colaborativo.

---

# 🔄 Fluxo Geral do NutriHub

```mermaid
flowchart TD
    A["👤 Usuário"] --> B["Criar conta / Login"]
    B --> C["Questionário inicial"]
    C --> D["Processamento das informações"]
    D --> E["Plano alimentar"]
    E --> F["Dashboard"]

    F --> G["Rotina alimentar"]
    F --> H["Acompanhamento do progresso"]

    G --> I["FastAPI"]
    H --> I

    I --> J["Banco de dados"]
    J --> I
    I --> F
```

---

# 👥 Fluxo de Desenvolvimento da Equipe

O desenvolvimento será realizado de forma colaborativa utilizando **Git e GitHub**.

```mermaid
flowchart LR
    A["Desenvolvedor"] --> B["Git"]
    B --> C["Commit"]
    C --> D["Branch"]
    D --> E["GitHub"]
    E --> F["Pull Request"]
    F --> G["Revisão"]
    G --> H["Merge"]
    H --> I["Código principal"]
```

---

# 📚 Observações

O NutriHub é um projeto acadêmico desenvolvido com o objetivo de aplicar conhecimentos de desenvolvimento de software, desenvolvimento web, APIs, bancos de dados, controle de versão e trabalho colaborativo.

A plataforma tem como finalidade auxiliar na organização e no acompanhamento da rotina alimentar, não substituindo a orientação de profissionais especializados em nutrição.

---

## 🛠️ Desenvolvido por

**Equipe NutriHub**

> `João Gomes` • `Tech Lead e DevOps`  
> `Lucas Saldanha` • `Front End`  
> `Asafe Silva` • `Back End`  
> `Jaylon Coelho` • `QA`
