# Reunião: escopo, validação do BP 2027 e orçamento

> Material de apoio preparado em 2026-12-02 (11 problemas levantados). Para cada problema: **diagnóstico → proposta → decisão a tomar → dono sugerido → prazo**.
> Referências: [Business Plan 2027](../plano-2027/business-plan-2027.md) · [Modelo financeiro](../plano-2027/MFive_Projecao_2027.xlsx)

## Pauta sugerida (~2h30)

| # | Bloco | Tempo |
|---|---|---|
| 1 | Validação do BP 2027: premissas, cenário Base, aporte | 30 min |
| 2 | **Organograma e papéis** (resolve a base dos itens 1, 5, 6 e 7) | 25 min |
| 3 | Processo comercial único + fluxo da Andressa como padrão + **modelos de parceria** | 30 min |
| 4 | Contrato → onboarding → operação (gates e prazos) | 20 min |
| 5 | Caixa: orçamento, alçadas e despesas compartilhadas | 25 min |
| 6 | Segurança da informação e equipamentos | 15 min |
| 7 | Pontos adicionais (seção 10) e encaminhamentos | 15 min |

---

## 1. Organograma e responsabilidades *(problema 4, a base dos demais)*

**Diagnóstico:** sem papéis definidos, as atividades ficam com quem estiver disponível. É isso que gera os problemas 1, 5, 6 e 7.

**Proposta:**

```mermaid
flowchart TD
    S["Sócios (conselho)<br/>Jackeline · Thalles · Adriano<br/>orçamento, investimentos, contratações"]
    A["Adriano<br/>Direção geral e financeiro<br/>caixa · aprovação de preço · assinatura"]
    C["Andressa<br/>Comercial<br/>dona do funil, do lead à assinatura"]
    K["Andréia<br/>Contratos e administrativo<br/>emissão, envio, arquivo, renovações"]
    T["Thalles<br/>Implantação e TI<br/>kick-off · setup · acessos · segurança"]
    J["Jackeline<br/>Operações BPO<br/>atendimento · qualidade · BI"]
    N["Analistas BPO<br/>(7 contratações em 2027)"]
    S --> A
    A --> C
    A --> K
    A --> T
    A --> J
    J --> N
```

**Matriz de responsabilidades** (R = executa · A = aprova/responde pelo resultado · C = consultado · I = informado)

| Processo | Adriano | Andressa | Andréia | Thalles | Jackeline |
|---|---|---|---|---|---|
| Prospecção e registro de leads | I | **R/A** | | C (indica) | |
| Diagnóstico e proposta | C | **R** | | C | C (escopo técnico) |
| Preço e condições | **A** | R | | | C |
| Emissão e envio do contrato | I | C | **R/A** | | |
| Assinatura | **R** | I | C | | |
| Implantação | I | I | | **R/A** | C |
| Operação BPO | I | | | C | **R/A** |
| Caixa da M-Five | **R/A** | | C | | C (executa como BPO) |
| Segurança e TI | I | | | **R/A** | C |
| Contratação de analistas | A | | | | **R** |

**Decisões:** ☐ aprovar o organograma · ☐ confirmar a Andréia como dona de contratos · ☐ confirmar Thalles com implantação **e TI/segurança**

---

## 2. Centralização comercial *(problemas 1 e 8)*

**Diagnóstico:** indicações chegam pelo Thalles, o fechamento é feito pelo Adriano, e as informações ficam espalhadas e divergentes. Ao mesmo tempo, a **Andressa já fez um fluxo completo e bem-sucedido** com um cliente, que pode virar o padrão.

**Proposta: uma porta de entrada e um dono.**
1. **Regra de ouro:** qualquer sócio que receber uma indicação **passa para a Andressa em até 24h** e não negocia. Quem indicou é informado de cada avanço.
2. **Registro único:** todo lead entra no **CRM** (sugestão: o CRM do próprio Omie, que a equipe já domina), com campos obrigatórios: origem, contato, nº de CNPJs, volume, sistemas e dores.
3. **Etapas padrão:** Lead → Qualificado (pré-diagnóstico) → Diagnóstico (reunião) → Proposta → Negociação → **Ganho** (contrato assinado) / Perdido (motivo).
4. **Preço caso a caso:** a Andressa monta a proposta com o modelo padrão e o **Adriano aprova o preço** antes do envio.
5. **Padronização:** mapear o fluxo que a Andressa já executou e transformar em procedimento (`processos/fluxo-comercial.md`). Ela conduz o mapeamento.
6. **Reunião comercial semanal** de 30 min com o funil aberto.

**Para preparar antes da reunião:** a Andressa descreve, passo a passo, o fluxo do cliente que deu certo: o que fez, com quem, em quanto tempo e com quais documentos.

**Decisões:** ☐ regra de ouro das indicações · ☐ ferramenta de CRM · ☐ etapas do funil · ☐ quem aprova o preço

---

## 3. Contrato antes da operação *(problemas 5 e 6)*

**Diagnóstico:** contratos não são enviados porque ninguém é dono da tarefa, e a operação começa sem contrato assinado.
**Riscos:** a M-Five atua **sem base legal de LGPD** como operadora de dados, **sem as limitações de responsabilidade** (cl. 10 do contrato), sem alçadas definidas e **sem garantia de pagamento**.

**Proposta:**
- **Dona: Andréia.** Contrato emitido a partir do modelo em `clientes/modelos/` e **enviado pelo Clicksign em até 2 dias úteis** depois do aceite da proposta.
- **Gate obrigatório:** **sem contrato assinado, não há kick-off, acesso a sistemas nem operação.**
- **Única exceção:** aceite formal da proposta por e-mail + aprovação do Adriano. Nesse caso, o contrato precisa ser assinado em até 7 dias, senão a operação é suspensa.
- Andréia mantém o **controle de contratos**: vigência, aniversário para o reajuste pelo IPCA, renovação e aditivos.

**Decisões:** ☐ dona de contratos · ☐ prazo de 2 dias úteis · ☐ gate "sem assinatura, sem operação" e a exceção

---

## 4. Onboarding do cliente *(problema 7)*

**Diagnóstico:** depois do fechamento, o cliente demora a chegar à operação. Não há passagem formal entre comercial, implantação e operação.

**Proposta: fluxo com prazos e "passagem de bastão".**

| Dia | Etapa | Dono | Entrega |
|---|---|---|---|
| D0 | Proposta aceita | Andressa | **Ficha do cliente** (dados do Anexo I: escopo, contas, volume, sistemas, aprovadores, alçadas) |
| D+2 | Contrato enviado | Andréia | Clicksign |
| D+5 | **Contrato assinado** (gate) | Adriano | — |
| D+7 | **Kick-off** com o cliente | Thalles + Andressa + Jackeline | Calendário, responsáveis, lista de acessos |
| D+10 | Acessos liberados | Thalles | Acessos individuais (nunca senha compartilhada) |
| D+10 a D+30 | Implantação e setup Omie | Thalles | Parametrização, treinamento |
| D+30 | **Go-live** + passagem para a operação | Thalles → Jackeline | Checklist de go-live assinado |
| D+60 | Primeira reunião de resultado | Jackeline | Relatório do mês |

Esse prazo é compatível com o BP, que considera o cliente pagando a partir do mês seguinte à assinatura. Base: [`processos/onboarding-cliente.md`](../processos/onboarding-cliente.md), que será preenchido com o fluxo da Andressa.

**Decisões:** ☐ prazos · ☐ ficha do cliente como documento obrigatório · ☐ quem conduz o kick-off

---

## 5. Organização do caixa *(problema 2)*

**Diagnóstico:** sem orçamento aprovado e sem alçadas, todos opinam e gastam sem aprovação prévia.

**Proposta:**
1. **O BP 2027 aprovado nesta reunião vira o orçamento oficial.** O que está nele já está autorizado.
2. **Alçadas de aprovação:**

| Despesa | Quem aprova |
|---|---|
| Prevista no orçamento, até R$ 500 | Responsável da área, com registro |
| Prevista no orçamento, acima de R$ 500 | Adriano |
| **Fora do orçamento**, até R$ 3.000 | Adriano |
| Fora do orçamento acima de R$ 3.000, **nova despesa recorrente** ou **contratação de pessoa** | **2 dos 3 sócios** |
| Investimentos, empréstimos, distribuição de lucros | **3 sócios** |

3. **Um único pagador:** solicitações (com NF ou boleto) até **terça**, e pagamentos programados **toda quinta**. Nada é pago fora desse fluxo.
4. **A M-Five como "cliente nº 1" do próprio BPO:** Omie próprio, conciliação e DRE mensal, operados pela equipe da Jackeline.
5. **Reunião mensal de orçado × realizado** com base na planilha do BP.
6. Conta bancária PJ exclusiva e, se houver, **um único cartão corporativo** com limite.

**Decisões:** ☐ valores das alçadas · ☐ dia de pagamento · ☐ M-Five no próprio Omie · ☐ data da reunião mensal

---

## 6. Despesas compartilhadas entre empresas *(problema 9)*

**Diagnóstico:** espaço e mão de obra são divididos com outra empresa, e não está claro quem paga o quê. Isso distorce o resultado da M-Five e pode gerar problema fiscal.

**Proposta:**
1. **Inventário** de tudo o que é compartilhado: aluguel, energia, internet, pessoas (quem atua nas duas empresas e em que proporção) e ferramentas.
2. **Critério de rateio** para cada item: área ou nº de pessoas para o espaço, % de tempo para as pessoas, uso para as ferramentas.
3. **Contrato de compartilhamento de despesas** entre as empresas, com **reembolso mensal documentado**. Validar o formato com o contador.
4. **Impacto no BP:** hoje o modelo considera **100% do aluguel (R$ 5.000)** e o pró-labore integral do Thalles na M-Five. Com o rateio, o resultado da M-Five tende a **melhorar**.

**Decisões:** ☐ lista de despesas compartilhadas · ☐ critério de rateio · ☐ quem formaliza com o contador

---

## 7. Segurança da informação *(problema 3, **urgente**)*

**Diagnóstico:** não há antivírus nas máquinas que tratam dados financeiros e bancários de clientes. O contrato padrão coloca a M-Five como **operadora de dados (LGPD)** e prevê acessos individualizados (cl. 5.5 e 9). Um incidente hoje seria indefensável.

**Proposta (dono: Thalles):**

| Medida | Prazo | Custo estimado |
|---|---|---|
| **Antivírus corporativo com gestão central** em todas as máquinas | Imediato (dez/26) | ~R$ 20/máquina/mês |
| **Gestor de senhas corporativo**. Proibir senhas por WhatsApp ou planilha | Dez/26 | ~R$ 20/usuário/mês |
| **Autenticação em 2 fatores** em e-mail, Omie e bancos | Dez/26 | — |
| Acessos **individuais** aos sistemas dos clientes (nunca login compartilhado) | Em cada onboarding | — |
| Backup automático dos arquivos da empresa | Jan/27 | incluso no Cloud |
| **Termo de confidencialidade** para todos os colaboradores | Jan/27 | — |
| Checklist de desligamento (revogar acessos no mesmo dia) | Jan/27 | — |

Já está no orçamento do BP: R$ 40 por pessoa/mês (~R$ 3,4 mil em 2027).

**Decisões:** ☐ ferramenta de antivírus e de gestor de senhas · ☐ prazo de implantação

---

## 8. Equipamentos *(problema 10)*

**Kit por colaborador** (preços estimados, **a cotar**):

| Item | Especificação sugerida | Estimativa |
|---|---|---|
| Computador (notebook) | i5/Ryzen 5, 16 GB, SSD 512 GB, Windows Pro | R$ 4.200 |
| Segundo monitor | 24" Full HD | R$ 800 |
| Fone | Headset com microfone | R$ 250 |
| Teclado | ABNT2 | R$ 120 |
| Suporte de notebook | Regulável | R$ 120 |
| Mouse | Sem fio | R$ 80 |
| Mousepad | Com apoio de punho | R$ 50 |
| **Total por kit** | | **R$ 5.620** |

**Cronograma de compras (cenário Base):** 1 kit em **mar, mai, jun, ago, set, nov e dez/27**, somando **7 kits = R$ 39,3 mil**, já incluídos no BP. Estão na aba *Equipamentos* da planilha e mudam automaticamente com o cenário.

**Regras propostas:**
- Compra no mês da contratação, depois da aprovação da contratação (2 dos 3 sócios).
- Equipamento entregue **com antivírus instalado** e **termo de responsabilidade** assinado.
- Inventário de patrimônio (Andréia).

**Decisões:** ☐ especificação do kit · ☐ a equipe atual precisa de kits? (hoje o BP considera que não) · ☐ comprar ou alugar notebooks

---

## 9. Padronização dos modelos de parceria *(problema 11)*

**Diagnóstico:** cada pessoa recebe uma proposta de parceria diferente. Os documentos atuais já mostram isso:
- a apresentação para a Campez oferece **White Label 80/20**;
- o contrato de parceria aceita **6 formas de remuneração** (comissão %, margem, fixo por cliente, faixa, pacote, híbrido);
- o BP considera **contabilidades que entregam leads, com a M-Five vendendo e repassando 20%**;
- as indicações que chegam pelo Thalles não têm regra nenhuma.

**Riscos:** parceiros comparando condições entre si, compromissos que ninguém registrou, margem imprevisível e contratos que não batem com o que foi prometido.

**Proposta: um catálogo com só 3 modelos, que ninguém oferece fora dele.**

| | **A. Indicação** | **B. Parceiro comercial** | **C. White Label** |
|---|---|---|---|
| Para quem | Qualquer pessoa ou empresa que indique um cliente | Contabilidades e consultorias com carteira de clientes | Contabilidades que querem oferecer BPO com a **própria marca** |
| O que o parceiro faz | Passa o contato e apresenta a M-Five | Entrega a base de leads e apresenta a M-Five aos clientes dele | Vende, fatura e é dono do relacionamento com o cliente |
| O que a M-Five faz | Vende, contrata, fatura e opera | **Vende, contrata, fatura e opera** com a marca M-Five | **Opera** com a marca do parceiro, sob supervisão contábil |
| Marca para o cliente | M-Five | M-Five | Parceiro |
| Quem fatura o cliente | M-Five | M-Five | Parceiro (que paga a M-Five) |
| Remuneração | **Comissão única**: _% de 1 mensalidade, a definir_ | **20% da mensalidade recebida**, enquanto o cliente estiver ativo | **80% M-Five / 20% parceiro** sobre o valor cobrado do cliente |
| Contrato | Termo simples de indicação _(a criar)_ | `contrato-parceria-comercial-white-label.md`, opção "faturamento direto pela M-Five + comissão" | `contrato-bpo-white-label-apoio-contabil.md` |
| No BP 2027 | ❌ não previsto | ✅ as 3 contabilidades atuais (11 clientes, repasse de R$ 33 mil) | ❌ não previsto |

**Regras comuns a todos os modelos:**
1. **A remuneração incide sobre o valor efetivamente recebido.** Cliente inadimplente não gera comissão.
2. **Implantação não gera comissão** (ela é feita por outra empresa).
3. **Preço caso a caso continua com a M-Five.** No White Label, o parceiro respeita o piso definido pela M-Five (cl. 6.3 do contrato de parceria).
4. **Proteção de carteira de 12 meses** nos dois sentidos (já prevista nos contratos).
5. **Sócios e colaboradores não recebem comissão de indicação.** As indicações do Thalles seguem para a Andressa (seção 2).
6. **Quem oferece parceria:** só a Andressa e o Adriano. **Exceções ao catálogo:** aprovação dos 3 sócios.
7. **Cadastro de parceiros:** uma lista única com parceiro, modelo, data, contrato assinado e clientes vinculados (Andréia).

**Transição:** levantar **tudo o que já foi prometido a cada parceiro** (Campez e as 3 contabilidades) e enquadrar cada caso em A, B ou C. Os casos que não se encaixam vão para a decisão dos sócios.

**Pontos de atenção:**
- Na Campez foi oferecido o **modelo C (White Label)**, enquanto o BP considera o **modelo B** para as contabilidades. Confirmar qual vale em cada caso.
- O texto do contrato de parceria permite várias formas de remuneração. Depois do catálogo aprovado, **ajustar o modelo para trazer só as opções dele**.

**Decisões:** ☐ aprovar o catálogo A/B/C · ☐ valor da comissão do modelo A · ☐ confirmar 20% (B) e 80/20 (C) · ☐ quem pode oferecer · ☐ enquadrar os parceiros atuais

---

## 10. Pontos que ficaram de fora da lista *(sugestões do Claude)*

| # | Ponto | Por que importa |
|---|---|---|
| A | **Acordo de sócios** | O Adriano vai aportar até o breakeven. É empréstimo (com devolução) ou capital? Como fica a distribuição se 2 sócios recebem pró-labore e 1 não? E as regras de saída e dedicação? **Esse é o ponto mais sensível.** |
| B | **Papel e custo da Andréia** | Ela aparece na ata (contratos), mas **não está no BP**. Se tiver custo, o orçamento precisa incluir. |
| C | **Relação com a empresa de implantação** | A implantação fica fora da receita da M-Five. É preciso formalizar quem fatura, prazos, padrão de entrega e a passagem para a operação, além do papel do Thalles nas duas empresas (ligado ao item 6). |
| D | **Recebimento da própria M-Five** | Os contratos ainda trazem "[BOLETO/TRANSFERÊNCIA/PIX]" sem definição. Falta definir quem emite NF e boleto e a régua de cobrança (ata 001 cita os boletos). |
| E | **Margem mínima interna** | Sem tabela de preços, vale ter uma **calculadora interna** (custo do analista ÷ 6 clientes + licença + impostos + repasse) para nenhuma proposta sair abaixo do custo. Não é tabela, é piso. |
| F | **Rituais de gestão** | A reunião semanal (ata 001) ainda não tem data. Sugestão: semanal de 30 min (comercial + operação) e mensal para o BP (orçado × realizado). |
| G | **Recrutamento e treinamento** | São 7 contratações em 2027. Faltam perfil do analista, processo seletivo e **manual de rotina** (a pasta `processos/` está vazia). |
| H | **Seguro de responsabilidade civil profissional** | A M-Five agenda pagamentos de clientes. Um erro operacional pode custar caro. |
| I | **Política de privacidade do site** | Falta informar razão social e CNPJ, que já estão em `empresa/dados-cadastrais.md`. |

---

## Resumo das decisões a tomar

- [ ] Aprovar o BP 2027 (cenário Base) como **orçamento oficial**
- [ ] Aporte: valor da reserva (sugestão de R$ 45 mil) e formato (acordo de sócios)
- [ ] Organograma e matriz de responsabilidades
- [ ] Processo comercial único (regra das indicações, CRM, aprovação de preço)
- [ ] Catálogo de parcerias A/B/C e enquadramento dos parceiros atuais
- [ ] Dona de contratos + gate "sem assinatura, sem operação"
- [ ] Fluxo de onboarding com prazos
- [ ] Alçadas de aprovação e dia de pagamento
- [ ] Critério de rateio das despesas compartilhadas
- [ ] Segurança: ferramentas e prazo (urgente)
- [ ] Kit de equipamentos e se a equipe atual precisa de kits
- [ ] Encaminhar os pontos A–I

> Depois da reunião, envie as decisões ao Claude. Elas serão registradas em `atas/` e `decisoes/`, e os processos aprovados vão para `processos/`.
