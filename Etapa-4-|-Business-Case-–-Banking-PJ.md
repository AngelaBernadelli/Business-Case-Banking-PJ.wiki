#Tarefa 4 — Ciclo de vida mensal dos clientes ativos em Banking

## Objetivo da Tarefa 4

Enunciado (resumido):

> Criar uma visão mensal de ciclo de vida dos clientes ativos em Banking (`is_active_banking`), categorizando-os em:
>
> * Novos clientes
> * Ativados
> * Recorrentes
> * Reativados
>
> A soma desses grupos, em cada mês, deve bater com o total de clientes ativos em Banking calculado na Tarefa 3.

A ideia é sair de uma tabela no formato:

* uma linha por `client_id` + `month_date_transaction`

e chegar em uma visão consolidada:

* linhas = categorias (Novos, Ativados, Recorrentes, Reativados, Total)
* colunas = meses (Mês 1, Mês 2, Mês 3)

---

## Visão geral da solução

A query foi construída em três blocos principais:

1. `client_month_by_month`

   * Prepara a base de análise por cliente e mês, adicionando colunas derivadas com funções de janela:

     * mês anterior (`previous_month`),
     * primeiro mês ativo (`active_first_month`),
     * histórico de atividade antes do mês atual (`active_before_current`),
     * marcação de clientes cujo mês de cadastro = mês da transação (`identify_period`).

2. `resumo_por_mes`

   * A partir da CTE anterior, conta quantos clientes, em cada mês, caem em:

     * novos, recorrentes, ativados, reativados,
     * além do total de clientes ativos no mês.

3. SELECT final com `UNION ALL` (PIVOT manual)

   * Transforma a visão de “linhas por mês” em uma tabela no formato pedido:

     * linhas = categorias,
     * colunas = mês 1, 2, 3.

---

## Código completo

```sql
WITH client_month_by_month AS (
  SELECT
    client_id,
    registration_month_date,
    month_date_transaction,
    is_active_banking,

    -- Olha o mês anterior e retorna os recorrentes
    LAG(is_active_banking) OVER (
      PARTITION BY client_id
      ORDER BY month_date_transaction
    ) AS previous_month,

    -- Olha o primeiro mês quando de cliente ativo
    MIN(
      CASE 
        WHEN is_active_banking = TRUE 
        THEN month_date_transaction 
        ELSE NULL 
      END
    ) OVER (PARTITION BY client_id) AS active_first_month,
    
    -- Olha para o mês anterior ao atual
    SUM(
      CASE 
        WHEN is_active_banking = TRUE THEN 1 ELSE 0 
      END
    ) OVER (
      PARTITION BY client_id
      ORDER BY month_date_transaction
      ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING
    ) AS active_before_current,

    -- Olha para clientes com meses de entrada e transação iguais
    CASE 
      WHEN is_active_banking = TRUE
       AND registration_month_date = month_date_transaction
      THEN 'New'
      ELSE 'Old'
    END AS identify_period 
  FROM case_banking_pj.transactions_gold
),

resumo_por_mes AS (
  SELECT
    month_date_transaction,

    -- Clientes novos
    COUNT(DISTINCT CASE 
                     WHEN identify_period = 'New' 
                     THEN client_id 
                   END) AS clientes_novos,

    -- Clientes recorrentes
    COUNT(DISTINCT CASE 
                     WHEN is_active_banking = TRUE
                      AND previous_month    = TRUE
                     THEN client_id 
                   END) AS clientes_recorrentes,

    -- Clientes Ativados
    COUNT(DISTINCT CASE 
                     WHEN is_active_banking = TRUE
                      AND registration_month_date < month_date_transaction
                      AND month_date_transaction = active_first_month
                     THEN client_id
                   END) AS clientes_ativados,

    -- Clientes Reativados 
    COUNT(DISTINCT CASE 
                     WHEN is_active_banking       = TRUE
                      AND (previous_month = FALSE OR previous_month IS NULL)
                      AND active_before_current > 0
                     THEN client_id
                   END) AS clientes_reativados,

    -- Total de clientes ativos em Banking no mês 
    COUNT(DISTINCT CASE 
                     WHEN is_active_banking = TRUE 
                     THEN client_id 
                   END) AS total_clientes_ativos_mes

  FROM client_month_by_month
  GROUP BY month_date_transaction
)

-- PIVOT: linhas = categorias, colunas = meses
SELECT
  'Novos clientes' AS categoria,
  SUM(CASE WHEN month_date_transaction = 1 THEN clientes_novos             ELSE 0 END) AS mes_1,
  SUM(CASE WHEN month_date_transaction = 2 THEN clientes_novos             ELSE 0 END) AS mes_2,
  SUM(CASE WHEN month_date_transaction = 3 THEN clientes_novos             ELSE 0 END) AS mes_3
FROM resumo_por_mes

UNION ALL

SELECT
  'Recorrentes' AS categoria,
  SUM(CASE WHEN month_date_transaction = 1 THEN clientes_recorrentes       ELSE 0 END) AS mes_1,
  SUM(CASE WHEN month_date_transaction = 2 THEN clientes_recorrentes       ELSE 0 END) AS mes_2,
  SUM(CASE WHEN month_date_transaction = 3 THEN clientes_recorrentes       ELSE 0 END) AS mes_3
FROM resumo_por_mes

UNION ALL

SELECT
  'Ativados' AS categoria,
  SUM(CASE WHEN month_date_transaction = 1 THEN clientes_ativados          ELSE 0 END) AS mes_1,
  SUM(CASE WHEN month_date_transaction = 2 THEN clientes_ativados          ELSE 0 END) AS mes_2,
  SUM(CASE WHEN month_date_transaction = 3 THEN clientes_ativados          ELSE 0 END) AS mes_3
FROM resumo_por_mes

UNION ALL

SELECT
  'Reativados' AS categoria,
  SUM(CASE WHEN month_date_transaction = 1 THEN clientes_reativados        ELSE 0 END) AS mes_1,
  SUM(CASE WHEN month_date_transaction = 2 THEN clientes_reativados        ELSE 0 END) AS mes_2,
  SUM(CASE WHEN month_date_transaction = 3 THEN clientes_reativados        ELSE 0 END) AS mes_3
FROM resumo_por_mes

UNION ALL

SELECT
  'Total - Clientes ativos em Banking' AS categoria,
  SUM(CASE WHEN month_date_transaction = 1 THEN total_clientes_ativos_mes  ELSE 0 END) AS mes_1,
  SUM(CASE WHEN month_date_transaction = 2 THEN total_clientes_ativos_mes  ELSE 0 END) AS mes_2,
  SUM(CASE WHEN month_date_transaction = 3 THEN total_clientes_ativos_mes  ELSE 0 END) AS mes_3
FROM resumo_por_mes;
```

---

## Detalhamento da CTE `client_month_by_month`

Essa CTE é a base da análise. Ela pega a tabela `transactions_gold` (uma linha por cliente/mês) e adiciona colunas auxiliares para identificar o tipo de comportamento do cliente ao longo do tempo.

### Colunas base

```sql
SELECT
  client_id,
  registration_month_date,
  month_date_transaction,
  is_active_banking,
  ...
FROM case_banking_pj.transactions_gold
```

* `client_id`: cliente PJ.
* `registration_month_date`: mês de abertura da conta.
* `month_date_transaction`: mês de referência da atividade.
* `is_active_banking`: flag booleana indicando se o cliente foi ativo em Banking nesse mês.

### previous_month – atividade no mês anterior

```sql
LAG(is_active_banking) OVER (
  PARTITION BY client_id
  ORDER BY month_date_transaction
) AS previous_month,
```

* `LAG, função janela (is_active_banking)` olha o valor de `is_active_banking` do mês anterior, para o mesmo cliente.
* `PARTITION BY client_id`: reinicia a linha do tempo para cada cliente.
* `ORDER BY month_date_transaction`: define a ordem dos meses (1, 2, 3).

Uso:

* Será usado para identificar **recorrentes** (ativo no mês atual e também no anterior).
* Também é usado na lógica de **reativados** (não ativo no mês anterior, mas ativo agora, com histórico anterior).

### active_first_month – primeiro mês em que o cliente foi ativo

```sql
MIN(
  CASE 
    WHEN is_active_banking = TRUE 
    THEN month_date_transaction 
    ELSE NULL 
  END
) OVER (PARTITION BY client_id) AS active_first_month,
```

* O `CASE` mantém apenas os meses onde `is_active_banking = TRUE`.
* O `MIN(...) OVER (PARTITION BY client_id)` pega o menor `month_date_transaction` em que o cliente foi ativo.
* Resultado: o primeiro mês em que o cliente efetivamente transacionou em Banking.

Uso:

* Serve para diferenciar **Ativados** (primeira vez ativo depois do mês de cadastro).

### active_before_current – se o cliente já tinha histórico antes do mês atual

```sql
SUM(
  CASE 
    WHEN is_active_banking = TRUE THEN 1 ELSE 0 
  END
) OVER (
  PARTITION BY client_id
  ORDER BY month_date_transaction
  ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING
) AS active_before_current,
```

* O `CASE` transforma meses ativos em `1` e os demais em `0`.
* O `SUM(...) OVER (...)` acumula o total de meses ativos antes do mês atual.
* O trecho `ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING` indica:

  * somar “do começo da história” até a linha anterior.

Uso:

* Se `active_before_current > 0`, significa que o cliente já foi ativo alguma vez antes do mês atual.
* Essa informação é essencial para identificar **reativados**:

  * já foram ativos em algum momento,
  * estavam inativos no mês anterior,
  * voltaram a ficar ativos no mês atual.

### identify_period – marcar clientes cujo cadastro e atividade começam no mesmo mês

```sql
CASE 
  WHEN is_active_banking = TRUE
   AND registration_month_date = month_date_transaction
  THEN 'New'
  ELSE 'Old'
END AS identify_period 
```

* Marca como `'New'` quando:

  * o cliente está ativo em Banking (`is_active_banking = TRUE`)
  * e o mês de cadastro é igual ao mês de referência (`registration_month_date = month_date_transaction`).
* Caso contrário, marca como `'Old'`.

Uso:

* Essa coluna é usada para contar **Novos clientes**.

---

## CTE `resumo_por_mes` – contagem por categoria

A partir de `client_month_by_month`, esta CTE agrupa por mês e conta quantos clientes entram em cada categoria.

```sql
resumo_por_mes AS (
  SELECT
    month_date_transaction,
    ...
  FROM client_month_by_month
  GROUP BY month_date_transaction
)
```

### Novos clientes

```sql
COUNT(DISTINCT CASE 
                 WHEN identify_period = 'New' 
                 THEN client_id 
               END) AS clientes_novos,
```

* Usa `identify_period = 'New'`.
* Conta clientes cujo mês de cadastro = mês em que se tornaram ativos.
* Bate com a definição do enunciado:

  > abriu a conta no mês de referência e transacionou em Banking nesse mesmo mês.

### Recorrentes

```sql
COUNT(DISTINCT CASE 
                 WHEN is_active_banking = TRUE
                  AND previous_month    = TRUE
                 THEN client_id 
               END) AS clientes_recorrentes,
```

* `is_active_banking = TRUE`: ativo no mês atual.
* `previous_month = TRUE`: também ativo no mês anterior.
* Atende à definição:

  > transacionou no mês de referência e também no mês anterior.

### Ativados

```sql
COUNT(DISTINCT CASE 
                 WHEN is_active_banking = TRUE
                  AND registration_month_date < month_date_transaction
                  AND month_date_transaction = active_first_month
                 THEN client_id
               END) AS clientes_ativados,
```

* `is_active_banking = TRUE`: ativo no mês atual.
* `registration_month_date < month_date_transaction`: conta aberta em mês anterior.
* `month_date_transaction = active_first_month`: esse é o primeiro mês em que o cliente ficou ativo.

Definição:

> abriu a conta antes e transacionou pela primeira vez em Banking no mês de referência.

### Reativados

```sql
COUNT(DISTINCT CASE 
                 WHEN is_active_banking       = TRUE
                  AND (previous_month = FALSE OR previous_month IS NULL)
                  AND active_before_current > 0
                 THEN client_id
               END) AS clientes_reativados,
```

Condições:

* `is_active_banking = TRUE`: ativo no mês atual.
* `previous_month = FALSE OR previous_month IS NULL`:

  * não estava ativo no mês anterior (ou não existia mês anterior).
* `active_before_current > 0`:

  * já tinha histórico de atividade em algum mês anterior.

Definição:

> transacionou em Banking no mês de referência, já havia transacionado antes, mas no mês imediatamente anterior não transacionou.

### Total de clientes ativos no mês

```sql
COUNT(DISTINCT CASE 
                 WHEN is_active_banking = TRUE 
                 THEN client_id 
               END) AS total_clientes_ativos_mes
```

* Conta todos os clientes com `is_active_banking = TRUE` no mês.
* Essa métrica deve bater com a Tarefa 3.

---

## Pivot final – transformando linhas em colunas (Mês 1, 2, 3)

A última parte da query pega o resultado de `resumo_por_mes` (uma linha por mês) e o reorganiza no formato pedido:

* Linhas = categorias (Novos, Recorrentes, Ativados, Reativados, Total).
* Colunas = meses (Mês 1, 2, 3).

Cada bloco `SELECT ... UNION ALL` monta uma linha:

Exemplo para “Novos clientes”:

```sql
SELECT
  'Novos clientes' AS categoria,
  SUM(CASE WHEN month_date_transaction = 1 THEN clientes_novos ELSE 0 END) AS mes_1,
  SUM(CASE WHEN month_date_transaction = 2 THEN clientes_novos ELSE 0 END) AS mes_2,
  SUM(CASE WHEN month_date_transaction = 3 THEN clientes_novos ELSE 0 END) AS mes_3
FROM resumo_por_mes
```

* Para cada linha da categoria:

  * `mes_1` pega o valor de `clientes_novos` quando `month_date_transaction = 1`.
  * `mes_2` quando `month_date_transaction = 2`.
  * `mes_3` quando `month_date_transaction = 3`.
* O mesmo padrão é repetido para:

  * Recorrentes,
  * Ativados,
  * Reativados,
  * Total de clientes ativos em Banking.

O uso de `SUM` aqui é mais uma forma de garantir robustez caso no futuro existam mais meses ou mais linhas; no cenário atual (meses 1, 2 e 3) ele apenas consolida um valor por mês.

---

## Interpretação final

O resultado final apresenta exatamente a tabela pedida:

* Cada linha representa uma categoria de ciclo de vida:

  * Novos clientes,
  * Ativados,
  * Recorrentes,
  * Reativados,
  * Total de clientes ativos em Banking.

* Cada coluna (`mes_1`, `mes_2`, `mes_3`) mostra quantos clientes daquela categoria existem em cada mês.

A soma:

* `Novos + Ativados + Recorrentes + Reativados`,
  para cada coluna (mês), deve bater com:

* `Total - Clientes ativos em Banking`.

Isso garante que a segmentação de ciclo de vida está consistente com o total de clientes ativos calculado na Tarefa 3.
