# MFive — Central de conhecimento

Este repositório é o **condensador de todas as ideias e informações da MFive**, empresa de **BPO Financeiro**.
Toda sessão do Claude Code começa lendo este arquivo. Mantenha-o curto, atual e apontando para onde estão os detalhes.

## Sobre a empresa
- **Nome:** M-Five Tecnologia (marca no logo: *M-Five Gestão e Finanças*; no repositório: MFive)
- **Segmento:** BPO Financeiro — terceirização das rotinas financeiras **operacionais**
- **Site:** https://mfivetecnologia.com.br — conteúdo extraído em [`empresa/site-institucional.md`](empresa/site-institucional.md)
- **Sede/atuação:** Ribeirão Preto – SP e região · atendimento em todo o Brasil
- **Público-alvo:** empresas (PMEs) que querem organizar o financeiro sem montar estrutura interna completa — faixas de faturamento usadas no pré-diagnóstico: até R$ 30 mil, R$ 30–100 mil, R$ 100–300 mil, acima de R$ 300 mil/mês
- **Proposta de valor:** *"Seu financeiro mais organizado. Mais espaço para fazer sua empresa avançar."* — BPO Financeiro com proximidade: tecnologia organiza, a parceria entre pessoas faz a diferença
- **Pilares:** Proximidade · Clareza · Responsabilidade
- **Limites do serviço:** a M-Five executa a rotina combinada; **decisões, aprovações e alçadas ficam com o cliente**; BPO **não substitui o contador**; **não prometemos percentual de economia**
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
- **Tom de voz (site):** próximo, claro, cuidadoso, sem promessas exageradas — "a gente escuta", "combinados claros", "parceria".
- **Segurança / LGPD:** nunca grave aqui CNPJs/CPFs reais, extratos, senhas, tokens ou dados de clientes. Apenas modelos e conhecimento.
- Ao terminar uma tarefa, faça commit com mensagem descritiva em português.

## Glossário
- **BPO Financeiro:** Business Process Outsourcing — a MFive executa a rotina financeira do cliente.
- **CAP / CAR:** Contas a Pagar / Contas a Receber.
- **Conciliação bancária:** conferência entre lançamentos do sistema e o extrato bancário.
- **DRE:** Demonstração do Resultado do Exercício.
- _adicione aqui os termos internos da MFive_
