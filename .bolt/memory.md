# Project memory

## Product intent & audience

- App web (Vite + React) com funcionalidade de "ocorrências" e tela de login.
- Dados armazenados no Supabase (backend na nuvem), acessados pelo app.
- Finalidade/escopo completo ainda não inferidos.

## Brand personality & voice

- Comunicação com o usuário em português; tom tranquilizador e didático.

## Visual design & UX direction

- Nada inferido ainda sobre estética, cores, tipografia ou layout.

## Decisions, constraints & rationale

- Arquitetura: frontend Vite/React, backend interno em `server/` (porta 5000) via rotas `/api/app/*`, e integração com Supabase para persistência de dados (ex.: ocorrências, cadastros).
- O backend interno pode não estar disponível no ambiente; o app valida credenciais localmente como fonte primária de autorização e tenta contatar o servidor apenas para registrar a sessão — sem bloquear o acesso se ele estiver fora do ar.
- Verificação de sessão só encerra a sessão quando o servidor responde explicitamente que ela é inválida (evita logout indevido com servidor fora do ar).
- Mudanças no Supabase só ocorrem via migrações SQL deliberadas ou uso normal do app; push de código ao GitHub não altera dados do banco.
- Nenhuma credencial deve ser armazenada em memória nem em arquivos versionados; chaves de acesso ficam em `.env`, que deve estar fora do controle do Git.

## Open questions & assumptions

- Confirmar se login/sessão funcionam agora no app após a recarga da página; aguardando teste do usuário.
- Confirmar se `.env` está ignorado no Git antes de push (chaves do Supabase não devem ir ao repositório).
- Verificar se há outros pontos que falham sem o backend interno ativo.
- Finalidade do app e escopo das "ocorrências" ainda desconhecidos.