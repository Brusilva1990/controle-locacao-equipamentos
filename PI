# Controle de Locação de Equipamentos

Projeto Integrador · SENAC · Análise e Desenvolvimento de Sistemas
**Assunto:** Desenvolvimento de uma aplicação web utilizando boas práticas de desenvolvimento de software
**Professor:** Leandro C. Cardoso

Aplicação web para auxiliar uma pequena loja de locação de equipamentos de construção civil
(betoneiras, andaimes, marteletes, compactadores de solo, escoras metálicas, serras circulares)
a controlar **equipamentos, clientes e locações**.

## Problema

Hoje a loja registra as locações em cadernos e planilhas. É difícil saber quais equipamentos
estão disponíveis, com qual cliente cada um está e quais devoluções estão atrasadas, o que causa
perda de receita e retrabalho no atendimento.

## Objetivo

Cadastrar equipamentos e clientes, registrar locações e devoluções e consultar a disponibilidade,
tornando o controle da loja simples, organizado e confiável.

## Requisitos funcionais

| Código | Descrição |
|--------|-----------|
| RF01 | Cadastrar, alterar e excluir equipamentos (nome, categoria, valor da diária) |
| RF02 | Cadastrar, alterar e excluir clientes (nome, CPF/CNPJ, telefone) |
| RF03 | Registrar uma locação (cliente, equipamento, datas de retirada e devolução) |
| RF04 | Registrar a devolução; o equipamento volta a ficar disponível |
| RF05 | Consultar equipamentos por situação: disponível ou locado |
| RF06 | Listar as locações com devolução em atraso |

## Tecnologias

- **HTML** – estrutura das páginas (cadastros, locações e consultas)
- **CSS** – interface organizada e responsiva (celular e computador)
- **JavaScript** – regras de negócio (locações, devoluções, atrasos)
- **LocalStorage** – persistência no navegador, sem banco externo
- **Serviço REST** (2ª etapa) – ver [`api/`](api/README.md)

## Estrutura do repositório

```
controle-locacao-equipamentos/
├── README.md
├── CONTRIBUTING.md          # fluxo de trabalho do grupo no Git
├── .gitignore
├── docs/
│   ├── requisitos.md
│   ├── planejamento.md      # divisão de tarefas
│   ├── modelo-de-dados.md
│   └── apresentacao/        # slides da 1ª etapa (PPTX/PDF)
├── src/                     # aplicação web (abrir src/index.html)
│   ├── index.html
│   ├── equipamentos.html
│   ├── clientes.html
│   ├── locacoes.html
│   ├── consultas.html
│   ├── css/style.css
│   ├── js/
│   │   ├── utils.js         # funções auxiliares (datas, ids, formatação)
│   │   ├── storage.js       # acesso ao LocalStorage (CRUD genérico)
│   │   ├── equipamentos.js  # RF01, RF05
│   │   ├── clientes.js      # RF02
│   │   ├── locacoes.js      # RF03, RF04, RF06
│   │   └── consultas.js     # telas de consulta
│   └── assets/img/
├── api/                     # serviço REST (2ª etapa)
└── tests/
    └── plano-de-testes.md
```

## Como executar

1. Clone o repositório: `git clone <URL-DO-REPOSITORIO>`
2. Abra `src/index.html` no navegador (ou use a extensão *Live Server* do VS Code).

## Equipe

| Integrante | Responsabilidade |
|------------|------------------|
| Aelcio Freire Veloso | Levantamento das informações e requisitos |
| Bruna dos Santos Silva | Protótipo das telas (layout) |
| Gabriela Pereira Saldanha | Desenvolvimento HTML/CSS |
| Anselmo Gonçalves Magalhães | Desenvolvimento JavaScript e LocalStorage |
| Newton O Dwyer Neto | Integração com serviço REST (2ª etapa) |
| Michele dos Santos Gonçalves | Testes e documentação |

## Etapas

- [x] 1ª etapa – Planejamento (ver `docs/apresentacao/`)
- [ ] 2ª etapa – Implementação e integração com serviço REST
