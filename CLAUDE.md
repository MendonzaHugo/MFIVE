# MFive — Central de conhecimento

Este repositório é o **condensador de todas as ideias e informações da MFive**, empresa de **BPO Financeiro**.
Toda sessão do Claude Code começa lendo este arquivo. Mantenha-o curto, atual e apontando para onde estão os detalhes.

## Sobre a empresa
- **Nome:** MFive
- **Segmento:** BPO Financeiro (terceirização da gestão financeira de empresas)
- **Público-alvo:** _a preencher_
- **Proposta de valor:** _a preencher_
- Detalhes: [`empresa/`](empresa/)

## Mapa do repositório
| Pasta | Conteúdo |
|---|---|
| `empresa/` | Visão, missão, valores, identidade visual, equipe e papéis |
| `servicos/` | Portfólio de serviços, escopo de cada um, planos e precificação |
| `processos/` | SOPs: onboarding de cliente, rotinas diária/semanal/mensal, fechamento |
| `clientes/` | Modelos de contrato, checklists e templates (**nunca dados reais**) |
| `comercial/` | Pitch, propostas, objeções e FAQ |
| `ideias/` | Backlog de ideias e projetos futuros |
| `decisoes/` | Registro de decisões (o que foi decidido, quando e por quê) |
| `sistema/` | Especificações e, futuramente, código de sistemas da MFive |

## Regras para o Claude
- Idioma: **português do Brasil** em todos os documentos.
- Formato: Markdown (`.md`), um assunto por arquivo, nomes em `kebab-case` (ex.: `onboarding-cliente.md`).
- Ao receber informação nova, **salve no arquivo da pasta correspondente** e atualize este `CLAUDE.md` se mudar algo estrutural.
- Toda decisão relevante vira um arquivo em `decisoes/` (use o modelo em `decisoes/README.md`).
- Ideias soltas vão para `ideias/backlog.md`.
- **Segurança / LGPD:** nunca grave aqui CNPJs/CPFs reais, extratos, senhas, tokens ou dados de clientes. Apenas modelos e conhecimento.
- Ao terminar uma tarefa, faça commit com mensagem descritiva em português.

## Glossário
- **BPO Financeiro:** Business Process Outsourcing — a MFive executa a rotina financeira do cliente.
- **CAP / CAR:** Contas a Pagar / Contas a Receber.
- **Conciliação bancária:** conferência entre lançamentos do sistema e o extrato bancário.
- **DRE:** Demonstração do Resultado do Exercício.
- _adicione aqui os termos internos da MFive_
