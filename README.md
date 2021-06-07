# DSVendas

> Painel de vendas com gráficos e tabela paginada, do banco de dados à tela.

| | |
|---|---|
| **Origem** | Curso: Semana Spring React 3 (SDS 3), da DevSuperior |
| **Situação** | Concluído (2021); fora do ar |
| **Tecnologias** | Java 11 · Spring Boot 2.4 · PostgreSQL · TypeScript · React 17 · Bootstrap · ApexCharts |

<img src="docs/print.png" alt="Painel de vendas" width="760">

*Painel de vendas.*

## Sobre o projeto

O DSVendas mostra o desempenho de uma equipe de vendas: quanto cada vendedor vendeu, quantas visitas viraram negócio e a lista de todas as vendas.

O projeto vai de ponta a ponta. O servidor em Java busca e soma os dados no banco, e a página em React os transforma em gráficos e tabela. Foi feito na Semana Spring React, um evento da DevSuperior.

## Funcionalidades

- **Taxa de sucesso:** gráfico de barras com a porcentagem de visitas que viraram negócio, por vendedor.
- **Total vendido:** gráfico de rosca com a parte de cada vendedor.
- **Todas as vendas:** tabela com data, vendedor, clientes visitados, negócios fechados e valor, da mais recente para a mais antiga, 20 por página.
- Página inicial de apresentação, com acesso ao painel.

## Tecnologias

| Parte | Tecnologia | Para que serve aqui |
|---|---|---|
| Servidor | Java 11 e Spring Boot | API |
| | Spring Data JPA | Consultas e somas no banco |
| | Spring Security | Libera as rotas e o acesso da página |
| | H2 e PostgreSQL | Banco de testes na memória e banco de verdade |
| Página | React 17 e TypeScript | Telas |
| | React Router | Troca entre início e painel |
| | ApexCharts | Gráficos |
| | Bootstrap | Aparência |
| | Axios | Conversa com a API |

## Como funciona

```mermaid
flowchart LR
    A[React<br>porta 3000] -->|Axios| B[controllers]
    subgraph S["Spring Boot, porta 8080"]
    B --> C[service]
    C --> D[repositories]
    end
    D --> E[(H2 ou PostgreSQL)]
```

As somas dos gráficos são feitas no banco, com `GROUP BY`, e não na página. Assim, a tela recebe uma linha por vendedor, não importa quantas vendas existam. As respostas usam DTOs, objetos só com os campos que a tela precisa.

## Rotas da API

| Rota | O que devolve |
|---|---|
| `GET /sellers` | Os vendedores |
| `GET /sales?page=0&size=20&sort=date,desc` | As vendas, por página |
| `GET /sales/amount-by-seller` | Total vendido por vendedor |
| `GET /sales/success-by-seller` | Visitas e negócios por vendedor |

## Estrutura de pastas

```
backend/                 API em Java
  create.sql             criação das tabelas no PostgreSQL
  src/main/resources/    configurações de teste, desenvolvimento e produção
frontend/                página em React
  src/pages/             Home e Dashboard
  src/components/        gráficos, tabela, paginação, topo e rodapé
  src/types/             formato dos dados
  src/utils/             endereço da API e formatação
```

## Como rodar

**Precisa de:** Java 11 e Node.js.

```bash
cd backend && ./mvnw spring-boot:run     # http://localhost:8080
cd frontend && npm install && npm start  # em outro terminal: http://localhost:3000
```

Não precisa instalar banco: por padrão, o servidor usa um banco na memória, já com vendas de exemplo.

| Variável | Para que serve |
|---|---|
| `APP_PROFILE` | Perfil do servidor: `test` (padrão, na memória), `dev` ou `prod` (PostgreSQL) |
| `REACT_APP_BACKEND_URL` | Endereço da API usado pela página (padrão: `http://localhost:8080`) |

O `react-scripts` 4 é de 2021. Se aparecer `ERR_OSSL_EVP_UNSUPPORTED` num Node.js mais novo, rode antes `export NODE_OPTIONS=--openssl-legacy-provider`.

## O que vi no curso

<details>
<summary>Conteúdo por aula</summary>

### Primeiro Episódio

- Criação do projeto
- Adicionar Bootstrap e CSS ao projeto
- Adicionar componentes estáticos básicos
- Adicionar gráficos estáticos
- Implantação no Netlify

### Segundo Episódio

- Configuração de segurança
- Criar as entidades e o seed do banco
- Estrutuar o projeto em camadas
- Criar a busca paginada de vendas
- Criar as buscas agrupadas
- Validação no Postgres local
- Implantação no Heroku

### Terceiro Episódio

- Criação de rotas
- Página home e navegações
- First request
- DonutChart integration
- BarChart integration
- DataTable integration
- Pagination

</details>

## Autor

Hugo Coelho · [GitHub](https://github.com/iProHugoo)
