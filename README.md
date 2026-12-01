

# MindCare 🧠
Plataforma digital para acompanhamento e gestão de saúde mental, conectando pacientes e profissionais de forma simples, segura e eficiente.


## Sobre o Projeto

O MindCare é uma plataforma desenvolvida para auxiliar o acompanhamento contínuo de pacientes em tratamento psicológico e psiquiátrico.

A proposta do sistema é reduzir a dependência exclusiva dos relatos realizados durante as consultas, permitindo que informações importantes sobre o estado emocional do paciente sejam registradas ao longo do tempo. Dessa forma, os profissionais de saúde podem ter uma visão mais completa da evolução de cada pessoa e oferecer um acompanhamento mais preciso.

Além do monitoramento emocional, a plataforma também oferece recursos para gerenciamento de consultas, prontuários clínicos e orientações terapêuticas, centralizando informações importantes em um único ambiente.


## Tecnologias

<p>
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
