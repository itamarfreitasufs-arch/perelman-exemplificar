# Ficha-padrão do ecossistema

Proposta de 2 de dezembro de 2026, preparada com assistência de IA (Claude) para decisão de Itamar Freitas. Generaliza a estrutura das fichas EX01–EX10 da Perelman como modelo para toda categoria, código ou operação das skills do ecossistema (Jason, Walther, Sager, Perelman, Mariana, Domínios e as que vierem).

## Por que a ficha da Perelman

1. **Separa empréstimo e invenção.** Cada ficha diz o que vem da obra citada (âncora) e o que o protocolo acrescentou (adaptação, síntese, formalização). O leitor sabe o que pode atribuir a Perelman e Olbrechts-Tyteca e o que deve atribuir ao protocolo.
2. **Torna a categoria aplicável por outra pessoa.** Regra, indicadores, exemplo e exclusão permitem que dois codificadores apliquem o código sem consultar o autor.
3. **Tem regras de fronteira.** A seção 4 do protocolo decide os casos limítrofes entre pares de códigos (EX01 × EX03, EX05 × EX06). É aí que se concentram as discordâncias entre codificadores, e é isso que um piloto de concordância mede.

A ficha-padrão acrescenta dois campos que a Perelman ainda não tem por ficha: **acesso** e **validação**.

## Campos

| Campo | Obrigatório | Conteúdo |
|---|---|---|
| Código e nome | sim | Identificador estável (EX04, R02a, F3...) e nome curto. |
| Regra | sim | O que a categoria identifica, em uma ou duas frases. |
| Fórmula | quando houver | Forma simbólica ou esquemática. |
| Indicadores | sim | Marcas observáveis no texto que sustentam a atribuição. Um indicador sozinho não decide. |
| Exemplo-âncora | sim | Caso construído (identificado como tal) ou passagem documental com localizador. |
| Excluir | sim | O que parece pertencer à categoria e não pertence, com remissão ao código correto. |
| Fronteiras | quando houver | Remissão à regra que separa este código do vizinho mais confundível. |
| Âncora teórica | sim, ou "autoral" | Obra, edição e localizador (página, parágrafo, seção). |
| Estatuto | sim | *âncora*, *adaptação*, *síntese*, *formalização direta*, *extensão operacional* ou *autoral*. Pode combinar: "âncora (§79) + adaptação (aplicação à escrita acadêmica)". |
| Acesso | sim | *integral*, *trecho localizado*, *resumo ou sumário*, *exposição secundária*, *metadados* ou *não lido*, com data e edição. |
| Validação | sim | *não testada*, *teste de mesa*, *casos controlados (n)* ou *concordância entre codificadores (κ, n)*. |

## Regras

- Com acesso *não lido*, o estatuto é **autoral**, e a obra aparece apenas como correspondência proposta.
- Um localizador sem conferência na edição leva a marca "a conferir".
- Uma mudança de regra, indicadores ou fronteira altera a versão intermediária da skill (0.**x**.0). Mudanças só de âncora, acesso ou validação alteram a versão de correção.
- A ficha não substitui o protocolo. Ela é a unidade mínima que o protocolo aplica.

## Modelo em branco

```
### <CÓDIGO> — <Nome>

- **Regra.**
- **Fórmula.**
- **Indicadores.**
- **Exemplo-âncora.** (construído | documental: localizador)
- **Excluir.** (→ código correto)
- **Fronteiras.** (→ regra n)
- **Âncora teórica.** Autor (ano), obra, localizador.
- **Estatuto.** âncora | adaptação | síntese | formalização direta | extensão operacional | autoral
- **Acesso.** integral | trecho localizado | resumo ou sumário | exposição secundária | metadados | não lido — edição, data
- **Validação.** não testada | teste de mesa | casos controlados (n) | concordância (κ, n)
```

## Situação de aplicação (2/12/2026)

| Skill | Estrutura de ficha | Falta |
|---|---|---|
| Perelman | completa, exceto acesso e validação por ficha | acesso por ficha (ver protocolo, §5.1), validação |
| Sager | regra, fórmula, indicadores, exemplo, excluir, âncora (`grade.csv`) | estatuto e acesso: colunas acrescentadas em 2/12/2026, a revisar; fronteiras; validação |
| Walther | tipologia com definições, sem ficha | ficha para CAT, HIP, DIS, CONJ, MISTA e IND e para as funções textuais |
| Jason | critérios em prosa | ficha por critério do módulo 1 e por categoria de achado |
| Mariana | critérios em prosa | ficha por critério e por prioridade (P1, P2, P3) |
| Domínios | inventário de 17 relações, sem ficha | ficha por tipo de relação, com fronteiras (11/13/14, 16/predicação, 13/18) |
