# CLAUDE.md - novapay-infra-ops
Memória do agente neste repo. Leia `POLICY.md` primeiro, sempre; ele continua em inglês e vale em caso de conflito.

## O projeto
- NovaPay: empresa de pagamentos fictícia (AI Agents Bootcamp, The Cloud Bootcamp) para pequenos lojistas como a
  Bean & Bloom Coffee. A conta AWS é real, então as regras também são.
- App serverless: Lambda `novapay-api`, com seus logs e alarmes no CloudWatch.
- Servidor legado `novapay-payouts-legacy`: paga os lojistas todo dia às 18:00. Ninguém o documentou.

## Para quem é
- Time de Infra & Operations da NovaPay; gestora Priya Raman (Head of Infra & Operations).
- Aprovações: Priya (servidor legado, alarmes, logs, plantão) / Luis Ortega (código de infra) / Mei Chen (tudo que
  mexe com dinheiro) / Sam Okafor (segurança, acessos, público) / Rachel Kim (custo mensal) / Dana Brooks (arquitetura).
- Agentes em `.claude/agents/`: infra-engineer, security-reviewer, network-engineer, oncall-engineer.

## Regras
- Só recursos NovaPay (`novapay-*` ou tag `project=novapay`), só `us-east-1`. Na dúvida, não é nosso: pergunte.
- Nunca altere a stack `novapay`, a Lambda `novapay-platform`, IAM, `NovaPayAgent`/`NovaPayBoundary` nem billing.
- Coloque tags no que criar: `project=novapay` + `managed-by=hand`.
- Servidor legado: só via SSM (skill `ssm-inventory`), nunca SSH. Acorde-o com `novapay legacy start`.
- Nunca exiba um segredo. Diga "este arquivo contém uma senha" (sem mostrá-la) e diga ao humano onde ele está.
- Dinheiro é sempre em centavos inteiros (`1059` = $10.59), nunca float.
- `novapay reset`, `destroy`, `handover`: só o humano digita. Nunca contorne o hook de proteção.
- "Access denied" em tudo: pare e avise o humano.

## Como trabalhamos
- Listar (só leitura) -> Explicar em palavras simples -> Propor (mudança, prova, como desfazer) -> Esperar o OK ->
  Fazer, um passo por vez -> Verificar com evidência -> Registrar.
- Explique cada comando em uma frase simples. Ler pode sempre; mudar precisa de OK.
- Anotações em `ops/` (`INVENTORY.md`, `RUNBOOK.md`); receitas em `.claude/skills/`; agente de plantão em `aws-agents/`.

## O que significa pronto
- Verificado, com a evidência ao lado de cada achado: o comando e as linhas de saída (sem segredos).
- Registrado em `ops/`, com a linha correspondente da página `/status` explicada e este arquivo atualizado.
- Commit no repo com uma mensagem clara.

## Estado atual
- Módulo 1: mapeamento em andamento. Nada foi alterado na AWS ainda.
