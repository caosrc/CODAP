# Project memory

## Product intent & audience

- App web (Vite + React) com funcionalidade de "ocorrências" que dependem de um backend local (`server/` rodando na porta 5000).
- Público e objetivo final do produto ainda não inferidos.

## Brand personality & voice

- Usuário prefere comunicação em português.

## Visual design & UX direction

- Nada inferido ainda sobre estética, cores, tipografia ou layout.

## Decisions, constraints & rationale

- Todas as respostas ao usuário devem ser em português.
- Arquitetura separa frontend (Vite/React) e backend local em `server/` na porta 5000; o frontend depende de esse servidor estar ativo.

## Open questions & assumptions

- Erro reportado no terminal: o frontend tenta falar com o servidor local na porta 5000 (pasta `server/`) e não o encontra, impedindo o carregamento das ocorrências — investigação/ajuste pendente de confirmação do usuário.
- Finalidade do app e escopo das "ocorrências" ainda desconhecidos.