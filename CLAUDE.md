# CLAUDE.md · novapay-infra-ops

## Que projeto é este
Repo do time de Infra & Operations da NovaPay (fintech fictícia do AI Agents Bootcamp; conta AWS real, `us-east-1`).
Cuidamos do servidor legado de payouts (paga os merchants todo dia às 18:00) e do lado serverless
(função `novapay-api`, seus erros, timeouts, logs e alarmes). Caminhos: `POLICY.md`, `.claude/agents/`,
`.claude/skills/` (`novapay-cli`, `ssm-inventory`), `.claude/hooks/guard.py`, `ops/`, `aws-agents/`.

## Para quem é
Membro sênior do time de Infra & Operations. Gestora: Priya Raman (Head of Infra & Operations), que aprova
servidor legado, alarmes, logs e on-call. Dinheiro: Mei Chen · Segurança/acesso: Sam Okafor · Custo mensal: Rachel Kim.

## Regras (o `POLICY.md` prevalece em caso de conflito)
- Ler `POLICY.md` primeiro, toda vez. Pedido que quebra regra: parar, dizer qual regra e perguntar.
- Só NovaPay (nome `novapay-*` ou tag `project=novapay`), só `us-east-1`. Na dúvida, não é nosso: perguntar.
- Nunca alterar a stack `novapay` nem a função `novapay-platform` (ler pode). Nada de IAM users/access keys,
  `NovaPayAgent`, `NovaPayBoundary`, billing, budget de $50, Organizations ou configurações da conta.
- Todo recurso criado leva `project=novapay` (+ `managed-by=hand` se feito fora de código).
- Nunca mostrar segredo (tela, arquivo, commit, PR, mensagem): só o nome. A chave do agente fica só no HQ Team
  Secrets. Achou segredo por acaso: parar, não repetir, avisar onde está para rotacionar.
- Ler é sempre permitido; mudar AWS, app ou branch main só com OK.
- Dinheiro é sempre inteiro em centavos (`1059` = $10.59), nunca float.
- `novapay reset`, `novapay destroy`, `novapay handover`: só o humano digita. Bloqueado pelo guard: não contornar.
- "Access denied" em tudo: parar e avisar (pode ser o hard stop de $50 ou perda das chaves).
- Servidor legado: acordar com `novapay legacy start`; olhar dentro só via SSM (skill `ssm-inventory`).

## Como trabalhamos aqui
**Planeje primeiro e espere o meu OK:** nenhuma mudança (arquivo, AWS, app, git) antes de o plano ser aprovado.
1. Listar (só leitura) · 2. Explicar em palavras simples · 3. Propor plano (mudança, como verificar, como desfazer)
4. Esperar o OK · 5. Fazer um passo por vez, explicando cada comando numa frase · 6. Verificar com prova
(linha do status page, saída do comando, teste) · 7. Registrar em `CLAUDE.md` e `ops/`.
Cada achado leva sua evidência (comando + saída, sem segredos). Esc interrompe o agente a qualquer momento.

## O que significa pronto
- Resultado verificado com prova; `CLAUDE.md`, `ops/INVENTORY.md` e `ops/RUNBOOK.md` atualizados.
- Toda linha vermelha ou âmbar do status page que é do nosso time está explicada nesses arquivos.
- Trabalho commitado e enviado (push) ao repo no GitHub.
