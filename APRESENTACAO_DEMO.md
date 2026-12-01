# Roteiro da apresentação — MindCare

**Objetivo:** demo estável + narrativa clara. Sem feature nova. Sem abrir telas incompletas.

Preencha antes de começar:

| Perfil | E-mail | Senha |
|--------|--------|-------|
| Recepção | ________________ | ________ |
| Paciente | ________________ | ________ |
| Profissional (opcional) | ________________ | ________ |

Checklist 30 min antes: backend no ar · frontend no ar · login dos 2–3 perfis testado · paciente e profissional já cadastrados · horário livre para agendar.

---

## 1. Fala de abertura (≈ 1 min)

> O MindCare reduz a dependência só do que o paciente fala na sessão: ele registra o humor no dia a dia e a clínica agenda consultas com prevenção de conflito.  
> Priorizamos por valor: o **diário de humor** entrou na Sprint 1 porque agrega mais para o paciente e para o profissional. Na Sprint 2 avançamos o **módulo de agenda e consultas**.

Equipe (se pedirem): Pedro Lucas (SM/Gerente), Pedro Arthur (Frontend), Daniel Alves (Backend).

---

## 2. Caminho feliz da demo (≈ 6–8 min)

Faça **nessa ordem**. Se algo falhar, pule para o próximo passo marcado como “plano B”.

### Passo A — Login recepção
1. Abrir `/login`
2. Perfil **Recepção** → entrar
3. Destino esperado: `/recepcao/pacientes`

**Falar:** “Controle de acesso por perfil com autenticação real (JWT).”

### Passo B — Pacientes
1. Mostrar lista em `/recepcao/pacientes`
2. Abrir um paciente **já existente** (não inventar cadastro longo ao vivo, a menos que esteja treinado)

**Falar:** “Base cadastral da clínica — Sprint 1.”

### Passo C — Agenda / nova consulta
1. Ir em `/recepcao/agenda` ou `/recepcao/consultas/nova`
2. Agendar paciente + profissional + data/hora **livre**
3. Confirmar criação
4. Mostrar o compromisso na agenda do dia (`/recepcao/agenda`)

**Falar:** “Núcleo da Sprint 2: agendamento e agenda do dia.”

### Passo D — Conflito de horário (momento forte)
1. Tentar agendar **outra** consulta para o **mesmo profissional** no **mesmo horário**
2. Mostrar a rejeição / mensagem de conflito

**Falar:** “Regra de negócio crítica: integridade da agenda — sem sobreposição.”

### Passo E — Cancelar ou reagendar (rápido)
1. Abrir a consulta criada
2. Cancelar **ou** reagendar para outro horário livre

**Falar:** “Manutenção da agenda: cancelamento e reagendamento com a mesma regra de conflito.”

### Passo F — Login paciente + humor
1. Sair → `/login` → perfil **Paciente**
2. Ir em `/diario`
3. Registrar humor do dia (Bom ou Ruim) + comentário curto
4. Tentar registrar de novo no mesmo dia → deve **bloquear**
5. (Opcional) abrir `/historico`

**Falar:** “Valor antecipado na Sprint 1: registro diário e bloqueio de duplicata.”

### Passo G — Encerrar
Voltar ao slide / falar dívidas (seção 3). Não abrir triagem, alertas, auditoria nem relatórios.

---

## 3. Dívidas — fala honesta (≈ 30–45 s)

Use **uma** destas frases, sem alongar:

> A triagem na recepção ainda está como dívida técnica: a interface foi esboçada, mas a persistência completa fica para a próxima entrega.

> Alertas de humor consecutivos e o log LGPD de exclusões estão no backlog da Sprint 3; não entram no DoD do que demonstramos hoje.

> Relatórios operacionais avançados ainda estão em evolução; o foco entregue foi cadastro, humor e agenda com prevenção de conflito.

---

## 4. O que NÃO abrir na tela

| Rota / tela | Motivo |
|-------------|--------|
| `/recepcao/triagem` | UI sem API completa |
| `/recepcao/auditoria` | LGPD ainda incompleta |
| `/recepcao/relatorios` | Pode parecer pronto sem estar |
| `/profissional/alertas` | Stretch / incompleto |
| Cadastro longo de profissional do zero | API de create/update incompleta |

---

## 5. Plano B se algo quebrar

| Problema | Ação |
|----------|------|
| Backend fora | Mostrar slides + print/vídeo curto já gravado do caminho feliz |
| Login falha | Trocar conta; se persistir, pular para prints |
| Conflito não aparece | Confirmar mesmo profissional + mesmo horário exato; senão explicar a regra e mostrar teste unitário/doc |
| Humor já registrado hoje | Mostrar histórico e explicar a regra de um registro por dia |
| Tempo curto | Fazer só A → C → D → F (login, agendar, conflito, humor) |

---

## 6. Ordem sugerida dos slides (espelho da fala)

1. Problema / proposta de valor  
2. Equipe e papéis  
3. Backlog por sprint (S1 humor+cadastro · S2 consultas · S3 presc./LGPD)  
4. Demo ao vivo  
5. Testes (números: ~86 back / ~87 front; TF S1: 12 Pass, 1 Blocked)  
6. Dívidas e próximos passos  
7. Encerramento

---

## 7. Frases prontas se perguntarem

**“Por que humor na Sprint 1?”**  
> Porque entrega valor contínuo ao paciente e ao profissional entre sessões; autenticação e módulos mais pesados vieram depois ou em paralelo com a evolução do JWT.

**“E as prescrições?”**  
> Há fluxo clínico de prescrição em evolução (rascunho/emissão); o foco validado da Sprint 2 que demonstramos é agenda e conflito.

**“E a meta de 120 PF / LGPD?”**  
> O escopo total permanece no backlog; nesta apresentação evidenciamos o núcleo entregue e testado, com transparência sobre o que ainda é dívida.
