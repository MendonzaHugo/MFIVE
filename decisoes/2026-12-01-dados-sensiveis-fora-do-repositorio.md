# Dados sensíveis ficam fora do repositório

- **Data:** 2026-12-01
- **Status:** proposta (validar com a equipe)

## Contexto
O pacote com os documentos da empresa trazia contratos assinados (com CNPJ, CPF e endereços), listas com milhares de leads de terceiros e salários individuais.

## Decisão
O repositório guarda **conhecimento**: modelos limpos, escopo, valores contratados, números agregados e processos. Os **documentos originais e as listas nominais** ficam no drive da empresa.

## Consequências
- O Claude consegue responder sobre preços, escopo e contratos sem expor dados pessoais.
- Para trabalhar com uma lista de leads ou um contrato específico, o arquivo é enviado na sessão e não é gravado no Git.
