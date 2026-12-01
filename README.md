# acervo-horizonte

Sistema de gestão de acervo e empréstimos de livros do **Centro Cultural Horizonte**.

O centro recebe cada vez mais visitantes, especialmente na época de Natal, quando as atividades se intensificam. O objetivo é que os voluntários consigam saber quais livros existem, onde estão, quem pegou emprestado e quando devem ser devolvidos — sem planilhas soltas nem cadernos.

> **Status:** 🚧 em desenvolvimento

## Objetivos

- **Utilidade real:** organizar o acervo e os empréstimos do Centro Cultural Horizonte.
- **Portfólio:** projeto fullstack com boas práticas de mercado (API REST, testes, Docker, migrações de banco).
- **Estudo:** aprender Java e o ecossistema Spring na prática, do zero ao deploy.

## Funcionalidades planejadas

- [ ] Cadastro de livros e exemplares (um título pode ter várias cópias)
- [ ] Cadastro de leitores
- [ ] Registro de empréstimos e devoluções
- [ ] Controle de prazos e empréstimos em atraso
- [ ] Busca no acervo (título, autor, categoria)
- [ ] Login de voluntários/administradores

## Stack

### Backend

| Tecnologia | Uso |
|---|---|
| Java 25 (LTS) | Linguagem |
| Spring Boot 4 | Framework base |
| Maven | Build e dependências |
| Spring Web | API REST |
| Spring Data JPA | Persistência |
| Bean Validation | Validação de dados de entrada |
| Spring Security + JWT | Autenticação e autorização |
| Flyway | Versionamento/migrações do banco |
| springdoc-openapi | Documentação da API (Swagger UI) |
| JUnit 5, Mockito, Testcontainers | Testes unitários e de integração |

### Frontend

| Tecnologia | Uso |
|---|---|
| React + TypeScript | Interface |
| Vite | Build e servidor de desenvolvimento |
| React Router | Rotas |
| TanStack Query | Comunicação com a API e cache |
| Vitest + Testing Library | Testes |

### Infraestrutura

| Tecnologia | Uso |
|---|---|
| PostgreSQL | Banco de dados |
| Docker / Docker Compose | Ambiente local (banco e serviços) |
| GitHub Actions | CI: build e testes *(em breve)* |

## Estrutura do repositório (prevista)

```
acervo-horizonte/
├── backend/             # API REST em Spring Boot
├── frontend/            # SPA em React
└── docker-compose.yml   # PostgreSQL e serviços de apoio
```

## Como rodar

Em breve — as instruções serão adicionadas assim que o projeto for estruturado.
