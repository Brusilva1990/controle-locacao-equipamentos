# Fluxo de trabalho do grupo

## Branches

- `main`: versão estável, sempre funcionando. Ninguém faz commit direto nela.
- `develop`: integração do trabalho do grupo.
- `feature/<assunto>`: uma branch por tarefa (ex.: `feature/cadastro-equipamentos`).

## Passo a passo

```bash
git checkout develop
git pull
git checkout -b feature/cadastro-equipamentos
# ... trabalhar ...
git add .
git commit -m "feat: cadastro de equipamentos (RF01)"
git push -u origin feature/cadastro-equipamentos
```

Depois, abrir um **Pull Request** para `develop` e pedir revisão de outro integrante.

## Mensagens de commit

Prefixos: `feat:` (funcionalidade), `fix:` (correção), `docs:` (documentação),
`style:` (CSS/formatação), `test:` (testes), `refactor:` (reorganização de código).

## Padrões de código

- Nomes de arquivos em minúsculas, sem espaços.
- JavaScript: `camelCase` para variáveis e funções.
- Indentação de 2 espaços.
- Comentar regras de negócio que não sejam óbvias.
