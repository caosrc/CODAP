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
- O backend interno pode não estar disponível no ambiente; o app valida credenciais localmente como fonte primária de autorização e tenta contatar o servidor apenas para registrar a sessão — sem bloquear o acesso se ele estiver fora do ar.
- Mudança de estratégia: o fallback local antes era usado só em casos específicos, e respostas inesperadas do servidor fora do ar faziam o login falhar com "Usuário ou senha incorretos" mesmo com credenciais corretas.
- Verificação de sessão só encerra a sessão quando o servidor responde explicitamente que ela é inválida (evita logout indevido com servidor fora do ar).
- Nenhuma credencial deve ser armazenada em memória; valores existentes foram removidos.

## Open questions & assumptions

- Confirmar se login/sessão funcionam agora no app após a recarga da página; aguardando teste do usuário.
- Demais funcionalidades (ex.: ocorrências) ainda dependem do backend ativo — pendente verificar se há outros pontos que falham sem ele.
- Finalidade do app e escopo das "ocorrências" ainda desconhecidos.