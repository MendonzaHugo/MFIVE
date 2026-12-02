# MFive — Central de conhecimento

Este repositório é o **condensador de todas as ideias e informações da MFive**, empresa de **BPO Financeiro**.
Toda sessão do Claude Code começa lendo este arquivo. Mantenha-o curto, atual e apontando para onde estão os detalhes.

## Sobre a empresa
- **Nome:** M-Five Tecnologia (razão social **MFIVE TECNOLOGIA LTDA**, CNPJ 24.491.689/0001-62). Marca no logo: *M-Five Gestão e Finanças*. Ver [`empresa/dados-cadastrais.md`](empresa/dados-cadastrais.md)
- **Segmento:** BPO Financeiro — terceirização das rotinas financeiras **operacionais**
- **Site:** https://mfivetecnologia.com.br — conteúdo extraído em [`empresa/site-institucional.md`](empresa/site-institucional.md)
- **Sede/atuação:** Ribeirão Preto – SP e região · atendimento em todo o Brasil
- **Público-alvo:** empresas (PMEs) que querem organizar o financeiro sem montar estrutura interna completa — faixas de faturamento usadas no pré-diagnóstico: até R$ 30 mil, R$ 30–100 mil, R$ 100–300 mil, acima de R$ 300 mil/mês
- **Proposta de valor:** *"Seu financeiro mais organizado. Mais espaço para fazer sua empresa avançar."* — BPO Financeiro com proximidade: tecnologia organiza, a parceria entre pessoas faz a diferença
- **Linhas de negócio:** (1) BPO Financeiro · (2) ERP **Omie**: licenças e implantação · (3) Desenvolvimento e integrações ("Portal Dev", BI) · (4) **White Label para contabilidades** ("Projeto Contador", 80% M-Five / 20% contabilidade). Ver [`servicos/portfolio.md`](servicos/portfolio.md)
- **Clientes atuais:** More Cookies, Elerib, GCM Energia Solar, NO2/IC, Cadio, cliente de Franca. Ticket de R$ 800 a R$ 6.200/mês + implantação. Ver [`clientes/carteira.md`](clientes/carteira.md)
- **Sócios (1/3 cada):** Jackeline Freitas (atendimento a clientes, pró-labore R$ 4,5 mil), Thalles Mendonça (implantação, pró-labore R$ 4,5 mil), Adriano Mendonça (gestão, sem pró-labore, investidor). **Equipe:** Andressa (comercial), Andréia (contratos). Ver [`empresa/equipe.md`](empresa/equipe.md)
- **Ferramentas:** Omie (ERP padrão), Clicksign, Adapta Cloud/BI. Ver [`empresa/ferramentas.md`](empresa/ferramentas.md)
- **Pilares:** Proximidade · Clareza · Responsabilidade
- **Limites do serviço:** a M-Five executa a rotina combinada; **decisões, aprovações e alçadas ficam com o cliente**; BPO **não substitui o contador**; **não prometemos percentual de economia**
- **Plano 2027 (Base):** de 4 para 54 clientes, receita de R$ 906 mil, ponto de equilíbrio em abr/27, aporte de ~R$ 25 mil, lucro de R$ 48,5 mil/mês em dez/27. Meta dos sócios: R$ 50 mil/mês de distribuição, o que equivale a ~R$ 200 mil/mês de faturamento. Ver [`plano-2027/`](plano-2027/)
- Detalhes: [`empresa/`](empresa/)

## Mapa do repositório
| Pasta | Conteúdo |
|---|---|
| `empresa/` | Visão, missão, valores, identidade visual, equipe e papéis |
| `servicos/` | Portfólio de serviços, escopo de cada um, planos e precificação |
| `processos/` | SOPs: onboarding de cliente, rotinas diária/semanal/mensal, fechamento |
| `clientes/` | Carteira (nome, escopo e valores), modelos de contrato e resumo contratual |
| `comercial/` | Pitch, propostas, objeções e FAQ |
| `ideias/` | Backlog de ideias e projetos futuros |
| `atas/` | Atas das reuniões internas |
| `gestao/` | Materiais de gestão: pautas, propostas de organograma, processos internos e alçadas |
| `decisoes/` | Registro de decisões (o que foi decidido, quando e por quê) |
| `plano-2027/` | Business Plan 2027 (linha BPO) e modelo financeiro `.xlsx` |
| `sistema/` | Especificações e, futuramente, código de sistemas da MFive |

## Regras para o Claude
- Idioma: **português do Brasil** em todos os documentos.
- Formato: Markdown (`.md`), um assunto por arquivo, nomes em `kebab-case` (ex.: `onboarding-cliente.md`).
- Ao receber informação nova, **salve no arquivo da pasta correspondente** e atualize este `CLAUDE.md` se mudar algo estrutural.
- Toda decisão relevante vira um arquivo em `decisoes/` (use o modelo em `decisoes/README.md`).
- Ideias soltas vão para `ideias/backlog.md`.
- **Tom de voz (site):** próximo, claro, cuidadoso, sem promessas exageradas — "a gente escuta", "combinados claros", "parceria".
- **Segurança / LGPD:** de clientes, registre só **nome comercial, segmento, escopo e valores**. **Nunca** grave CNPJ/CPF de terceiros, endereços, nomes ou contatos de pessoas, listas de leads, salários individuais, extratos, senhas ou tokens. Os documentos originais ficam no drive da empresa. O CNPJ da própria M-Five pode ser registrado.
- **Preço:** não há tabela de preços. Tudo é precificado **caso a caso**, então nunca sugira planos ou tabela.
- **Site:** comunica só o BPO Financeiro. Não sugerir incluir Omie, Dev ou White Label (decisão de 2026-12-02).
- Contratos e propostas: partir dos modelos em `clientes/modelos/` e `comercial/propostas.md`, e rodar o checklist de consistência antes de enviar.
- Ao terminar uma tarefa, faça commit com mensagem descritiva em português.

## Glossário
- **BPO Financeiro:** Business Process Outsourcing — a MFive executa a rotina financeira do cliente.
- **CAP / CAR:** Contas a Pagar / Contas a Receber.
- **Conciliação bancária:** conferência entre lançamentos do sistema e o extrato bancário.
- **DRE:** Demonstração do Resultado do Exercício.
- **White Label / Projeto Contador:** a contabilidade oferece o BPO com a marca dela, e a M-Five executa.
- **Portal Dev:** painéis e integrações sob medida desenvolvidos pela M-Five sobre o Omie.
- **Anexo I:** anexo do contrato que define atividades, alçadas, responsáveis e valores de cada cliente.
- **Alçada:** limite de valor até o qual um pagamento pode ser aprovado por determinado responsável.
- **Go-live:** fim da implantação, quando a operação está estabilizada (30–60 dias).
