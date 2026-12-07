# Project memory

## Product intent & audience

- App web (Vite + React) com funcionalidade de "ocorrências" e tela de login.
- Finalidade/escopo completo ainda não inferidos.

## Brand personality & voice

- Comunicação com o usuário em português.

## Visual design & UX direction

- Nada inferido ainda sobre estética, cores, tipografia ou layout.

## Decisions, constraints & rationale

- Arquitetura separa frontend (Vite/React) e backend interno em `server/` (porta 5000), acessado via rotas `/api/app/*` (ex.: `/api/app/login`, verificação de sessão).
- O backend interno pode não estar disponível no ambiente; para garantir acesso, o login valida credenciais localmente no app como fallback quando o servidor está inacessível.
- Verificação de sessão ajustada para só encerrar a sessão quando o servidor responder explicitamente que ela é inválida (evita logout indevido com servidor fora do ar).

## Open questions & assumptions

- Credenciais válidas conhecidas: usuário `lafaiete`, senha `1234` (confirmadas no código do servidor).
- Confirmar se login/sessão funcionam agora no app; aguardando teste do usuário.
- Demais funcionalidades (ex.: ocorrências) ainda dependem do backend ativo — pendente verificar se há outros pontos que falham sem ele.
- Finalidade do app e escopo das "ocorrências" ainda desconhecidos.