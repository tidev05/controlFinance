# 📊 Sistema de Controle Financeiro Familiar

Este projeto é um **Sistema de Controle Financeiro Familiar** projetado para organizar, categorizar e monitorar a saúde financeira do lar. Ele permite o acompanhamento conjunto de receitas e despesas entre os familiares, estabelecimento de tetos orçamentários mensais e poupança inteligente por meio de metas ("cofrinhos").

A aplicação conta com um design **Premium em Modo Escuro (Dark Mode)**, interações responsivas, lógica reativa avançada e persistência relacional segura.

---

## 🛠️ Tecnologias Utilizadas

O sistema foi estruturado em três camadas principais:

### 1. Front-end (Angular)
* **Framework**: Angular (v19+) com arquitetura moderna e reativa baseada em **Signals**.
* **Estilização**: **CSS Vanilla estruturado**, utilizando variáveis customizadas, efeitos de desfoque de fundo (glassmorphism), transições suaves de opacidade e micro-interações em botões e inputs.
* **Componentização**: Arquitetura standalone que elimina a complexidade de módulos tradicionais e garante carregamento ágil.
* **Internacionalização**: Pipes configurados com a localização `pt-BR` para exibição correta de datas e valores monetários em Real (R$).

### 2. Back-end (Java)
* **Framework**: **Spring Boot 3.3.x** estruturado sob o padrão de API RESTful.
* **Banco de Dados/ORM**: **Spring Data JPA** e Hibernate para mapeamento objeto-relacional.
* **Compilação e Ferramentas**: Maven (utilizando Maven Wrapper `mvnw`).
* **Nota de Compatibilidade**: Código escrito inteiramente em **Java 21 Puro** sem dependência de processadores de anotação externos (como Lombok), garantindo compilação nativa estável em versões mais recentes do JDK (incluindo JDK 25).

### 3. Banco de Dados & Infraestrutura
* **Banco de Dados**: **MySQL 8.0** para garantir transações seguras e cruzamento eficaz de dados.
* **Containerização**: **Docker Compose** para orquestração automática do banco de dados local.

---

## 📐 Modelo de Dados (MySQL)

As tabelas do banco de dados relacional estão estruturadas conforme o diagrama abaixo:

```mermaid
erDiagram
    MEMBRO_FAMILIA ||--o{ RECEITA : "recebe"
    MEMBRO_FAMILIA ||--o{ DESPESA : "gasta"
    CATEGORIA ||--o{ DESPESA : "classifica"
    
    MEMBRO_FAMILIA {
        int id PK
        string nome
        string relacao
    }
    
    CATEGORIA {
        int id PK
        string nome
        decimal teto_gastos
    }
    
    RECEITA {
        int id PK
        string descricao
        decimal valor_previsto
        decimal valor_realizado
        string tipo "FIXO / VARIAVEL"
        string frequencia "MENSAL / UNICO"
        date data_recebimento
        int membro_id FK
    }
    
    DESPESA {
        int id PK
        string descricao
        decimal valor
        string tipo "FIXO / VARIAVEL"
        string metodo_pagamento "PIX / DINHEIRO / CARTAO_CREDITO"
        date data_pagamento
        int categoria_id FK
        int membro_id FK
    }
    
    META_ECONOMIA {
        int id PK
        string nome
        decimal valor_alvo
        decimal valor_poupado
        date data_limite
    }
```

---

## 🌟 Funcionalidades Detalhadas

### 1. Painel de Controle (Dashboard) Reativo
* **Saldo em Tempo Real**: Exibe o saldo consolidado de caixa da família (total de receitas realizadas subtraindo as despesas efetuadas).
* **Teto de Gastos com Alertas Visuais**:
  * Para cada categoria cadastrada (ex: Alimentação, Transporte), o sistema compara o teto orçamentário definido com os gastos reais do mês atual.
  * **Barra Verde**: Gastos confortáveis abaixo de 80% do limite.
  * **Barra Amarela (Alerta)**: Gastos entre 80% e 99% do limite.
  * **Barra Vermelha (Estouro)**: Gastos que atingiram ou superaram 100% do limite da categoria.
* **Resumo Familiar Cruzado**: Tabela comparativa que lista receitas, despesas e saldo líquido obtido individualmente por cada membro da família no mês.

### 2. Gerenciamento de Receitas (Entradas)
* Diferenciação entre receita **prevista** (estimativa) e **realizada** (dinheiro em conta).
* Associação direta ao familiar que obteve o ganho.
* Classificação em tipo (**Fixo** ou **Variável**) e frequência (**Única** ou **Mensal**).
* **Automação de Recorrências**: Rotina que clona receitas fixas mensais do período anterior para o mês atual, impedindo cadastros repetitivos de salários. Executado na inicialização do backend ou via acionamento manual.

### 3. Classificação de Despesas (Saídas)
* Lançamentos categorizados com definição de peso: **Fixas** (Aluguel, Internet) ou **Variáveis** (Mercado, Lazer).
* Registro do **Método de Pagamento** (Pix, Dinheiro físico ou Cartão de Crédito).
* Relação direta com o membro familiar que realizou a despesa.

### 4. Metas de Economia (Cofrinhos)
* Criação de cofrinhos virtuais personalizados (ex: *"Reserva de Emergência"*, *"Viagem de Férias"*).
* Acompanhamento de progresso com barra percentual dinâmica.
* Recurso de **depósito rápido** diretamente na interface para poupar novos valores instantaneamente no banco de dados.

---

## 🚀 Como Executar o Projeto Localmente

### Pré-requisitos
* **Docker** e **Docker Compose** instalados.
* **Java JDK 21+** (compatível até JDK 25).
* **Node.js** (v18+) e **NPM**.

---

### Passo 1: Subir o MySQL (Docker)
Na raiz do projeto (`c:\controlFinance`), execute o comando para inicializar o banco de dados:
```bash
docker-compose up -d
```
> **Nota:** Esse comando criará o banco MySQL na porta `3306` e aplicará automaticamente o script [`schema.sql`](file:///c:/controlFinance/database/schema.sql), populando a base com membros, categorias e movimentações fictícias pré-configuradas.

---

### Passo 2: Executar o Back-end (Spring Boot)
Navegue até o diretório do backend e inicie a API:
```bash
cd backend
.\mvnw.cmd spring-boot:run
```
O servidor inicializará na porta `8080` (endpoints baseados em `http://localhost:8080/api`).

---

### Passo 3: Executar o Front-end (Angular)
Navegue até o diretório do frontend, instale as dependências (caso não estejam instaladas) e inicie o servidor local:
```bash
cd frontend
npm install
npm start
```
A interface do usuário estará disponível no navegador em: **`http://localhost:4200`**.

---

## 💾 Carga Inicial de Testes (Seed Data)
Para facilitar sua validação imediata, a carga do banco de dados inclui:
* **Membros da Família**: Carlos (Pai), Ana (Mãe), Lucas (Filho).
* **Alertas Visuais no Dashboard**:
  * A categoria **Lazer** (teto de R$ 400,00) possui despesas no valor de R$ 330,00 (82.5% de consumo), gerando a **sinalização amarela** de alerta.
  * A categoria **Saúde** (teto de R$ 300,00) possui despesas no valor de R$ 310,00 (103.3% de consumo), gerando a **sinalização vermelha** de estouro.
* **Metas de Poupança**: Reserva de Emergência (R$ 15.000,00 almejados), Viagem de Férias e Troca de Carro, já com parcelas poupadas prontas para novos depósitos.
