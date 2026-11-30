<p align="center">
  <img src="https://img.shields.io/badge/MindCare-Saúde%20Mental-2D6A4F?style=for-the-badge" alt="MindCare" />
</p>

<h1 align="center">MindCare</h1>

<p align="center">
  Plataforma web para acompanhamento de saúde mental:<br />
  registro de humor, agenda de consultas e apoio ao prontuário clínico.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
</p>

---

## Tecnologias

<p align="center">
  <a href="https://react.dev/"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" height="48" alt="React" /></a>
  &nbsp;&nbsp;
  <a href="https://www.typescriptlang.org/"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" height="48" alt="TypeScript" /></a>
  &nbsp;&nbsp;
  <a href="https://vitejs.dev/"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/vitejs/vitejs-original.svg" height="48" alt="Vite" /></a>
  &nbsp;&nbsp;
  <a href="https://www.java.com/"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" height="48" alt="Java" /></a>
  &nbsp;&nbsp;
  <a href="https://spring.io/projects/spring-boot"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/spring/spring-original.svg" height="48" alt="Spring" /></a>
  &nbsp;&nbsp;
  <a href="https://www.postgresql.org/"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" height="48" alt="PostgreSQL" /></a>
  &nbsp;&nbsp;
  <a href="https://www.docker.com/"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" height="48" alt="Docker" /></a>
  &nbsp;&nbsp;
  <a href="https://git-scm.com/"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" height="48" alt="Git" /></a>
</p>

| Camada | Tecnologias |
|--------|-------------|
| **Frontend** | React, TypeScript, Vite |
| **Backend** | Java, Spring Boot |
| **Banco de dados** | PostgreSQL |
| **Autenticação** | JWT + refresh token (cookie) |
| **Testes** | Vitest / Testing Library · JUnit / Mockito |
| **Infra** | Docker, Git, GitHub |

```text
  React + TypeScript (Vite)
            │
            ▼
      API Spring Boot
            │
            ▼
        PostgreSQL
```

---

## Funcionalidades

- Autenticação por perfil (paciente, profissional e recepção)
- Cadastro e gestão de pacientes
- Registro diário de humor com histórico
- Agenda de consultas com prevenção de conflito de horário
- Cancelamento e reagendamento de consultas
- Prescrições e orientações clínicas vinculadas à consulta

---

## Equipe

| Nome | Papel |
|------|--------|
| Pedro Lucas Silva Batista | Gerente de Projeto / Scrum Master |
| Pedro Arthur de Holanda Nery | Desenvolvedor Frontend |
| Daniel Lucas Alves da Silva | Desenvolvedor Backend |

---

## Como executar

### Backend

```bash
cd backend
mvn spring-boot:run
```

### Frontend

```bash
cd frontend
npm ci
npm run dev
```

---

## Testes

```bash
# Backend
cd backend
mvn test

# Frontend
cd frontend
npm run test:run
```

---

## Documentação

| Arquivo | Conteúdo |
|---------|----------|
| [`APRESENTACAO_DEMO.md`](./APRESENTACAO_DEMO.md) | Roteiro da demonstração |
| [`backend/routes.md`](./backend/routes.md) | Rotas da API |
| [`backend/tests.md`](./backend/tests.md) | Casos de teste do backend |
| [`frontend/tests/CASOS_DE_TESTE.md`](./frontend/tests/CASOS_DE_TESTE.md) | Casos de teste do frontend |
