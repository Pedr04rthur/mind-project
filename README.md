# MindCare (MindProject)

Plataforma web para acompanhamento de saúde mental: registro de humor, agenda de consultas e apoio ao prontuário clínico.

## Equipe

| Nome | Papel |
|------|--------|
| Pedro Lucas Silva Batista | Gerente de Projeto / Scrum Master |
| Pedro Arthur de Holanda Nery | Desenvolvedor Frontend |
| Daniel Lucas Alves da Silva | Desenvolvedor Backend |

## Stack

| Camada | Tecnologia |
|--------|------------|
| Frontend | React, TypeScript, Vite |
| Backend | Java, Spring Boot |
| Banco | PostgreSQL |
| Auth | JWT + refresh token (cookie) |
| Testes | Vitest / Testing Library (front); JUnit / Mockito (back) |

```text
Cliente (React/TS)
        │
        ▼
   API Spring Boot
        │
        ▼
    PostgreSQL
```

## O que demonstrar com segurança

- Login por perfil (paciente, profissional, recepção)
- Cadastro / listagem de pacientes (recepção)
- Registro diário de humor + bloqueio de duplicata no mesmo dia
- Agendamento de consulta e prevenção de conflito de horário
- Cancelar / reagendar e agenda do dia

## Dívidas conhecidas (não abrir na demo)

- Triagem: interface existe; API/persistência ainda incompleta
- Alertas de humor e auditoria LGPD (`LogExclusoes`): previstos; não fechar como prontos
- Relatórios operacionais e alguns fluxos de profissional ainda em evolução

## Como subir (resumo)

```bash
# Backend
cd backend
mvn spring-boot:run

# Frontend
cd frontend
npm ci
npm run dev
```

Credenciais de demo: use as contas já carregadas no ambiente local do time (anote no roteiro da apresentação).

## Testes

```bash
# Backend
cd backend && mvn test

# Frontend
cd frontend && npm run test:run
```

## Documentação útil

- `APRESENTACAO_DEMO.md` — roteiro da demo e fala de amanhã
- `backend/routes.md` — rotas da API
- `backend/tests.md` — casos de teste do backend
- `frontend/tests/CASOS_DE_TESTE.md` — casos de teste do frontend
