<h1> Business Case – PicPay | Documentação Técnica (SQL Pipeline)</h1>
<h2> Introdução</h2>
<p>Este repositório documenta a construção da <strong>pipeline de dados SQL</strong> para o <strong>Business Case – PicPay</strong>.<br>
Todas as etapas foram desenvolvidas no <strong>MySQL Workbench</strong>, seguindo as orientações do desafio técnico.</p>
<blockquote>
<p> <strong>Trecho original do case:</strong><br>
“Esperamos que você faça todos os cálculos e manipulações usando uma ferramenta de dados baseada em SQL.”</p>
</blockquote>
<p>O projeto foi estruturado com base em um <strong>modelo de arquitetura em camadas</strong> — <strong>Bronze → Silver → Gold</strong> — com o objetivo de garantir <strong>qualidade, rastreabilidade e governança dos dados</strong>, além de permitir reprocessamentos e auditorias futuras.</p>
<hr>
<h2> Ferramentas Utilizadas</h2>

Ferramenta | Finalidade
-- | --
MySQL Workbench | Criação e manipulação das tabelas SQL, execução das queries e modelagem do banco.
Linguagem SQL | Implementação da pipeline (DDL, DML, CTEs e funções de janela).
Excel | Validação e comparação dos resultados obtidos em cada fase.
GitHub | Versionamento e documentação do projeto.
---

#  Business Case – PicPay | Documentação Técnica (SQL Pipeline)

## Introdução

Este repositório documenta a construção da **pipeline de dados SQL** para o **Business Case – PicPay**.
Todas as etapas foram desenvolvidas no **MySQL Workbench**, seguindo as orientações do desafio técnico.

> **Trecho original do case:**
> “Esperamos que você faça todos os cálculos e manipulações usando uma ferramenta de dados baseada em SQL.”

O projeto foi estruturado com base em um **modelo de arquitetura em camadas** — **Bronze → Silver → Gold** — com o objetivo de garantir **qualidade, rastreabilidade e governança dos dados**, além de permitir reprocessamentos e auditorias futuras.

---

## Ferramentas Utilizadas

| Ferramenta          | Finalidade                                                                        |
| ------------------- | --------------------------------------------------------------------------------- |
| **MySQL Workbench** | Criação e manipulação das tabelas SQL, execução das queries e modelagem do banco. |
| **Linguagem SQL**   | Implementação da pipeline (DDL, DML, CTEs e funções de janela).                   |
| **Excel**           | Validação e comparação dos resultados obtidos em cada fase.                       |
| **GitHub**          | Versionamento e documentação do projeto.                                          |

---

## Arquitetura da Pipeline

| Camada     | Função Principal          | Características                                                  |
| ---------- | ------------------------- | ---------------------------------------------------------------- |
| **Bronze** | Armazenar os dados brutos | Dados originais do `.csv`, sem transformação.                    |
| **Silver** | Normalização e tipagem    | Aplicação de limpeza, formatação e criação de colunas derivadas. |
| **Gold**   | Agregações e métricas     | Cálculo de indicadores analíticos e visão consolidada.           |

---

## Etapa 1 — Criação da Tabela Bronze (`transactions_bronze`)

### O que é a Camada Bronze?

A **Camada Bronze** representa o ponto de **ingestão dos dados brutos**, isto é, exatamente como foram recebidos da fonte original.
Nesta etapa:

* Nenhuma limpeza, filtro ou transformação é aplicada;
* Os dados são armazenados de forma **imutável e íntegra**;
* Serve como **ponto de partida** e **backup histórico** dos dados originais;
* Permite **reprocessar** as próximas camadas sem perda de informação.

---

### Criação da Tabela

```sql
CREATE TABLE case_banking_pj.transactions_bronze (
  client_id TEXT,
  month_date_transaction TEXT,
  registration_month_date TEXT,
  product_type TEXT,
  direction TEXT,
  client_action TEXT,
  is_approved TEXT,
  total_value TEXT
);
```

---

### Ficha Técnica

| Item               | Descrição                                                                                        |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| **Comando SQL**    | `CREATE TABLE` – define a estrutura da tabela com as mesmas colunas do arquivo `.csv`.           |
| **Tipos de Dados** | Todas as colunas foram definidas como `TEXT`, garantindo compatibilidade com o formato original. |
| **Finalidade**     | Armazenar os dados como foram recebidos do arquivo para garantir rastreabilidade.                |

---

### Verificação do Carregamento

Após a criação da tabela, os dados foram importados via **Table Import Wizard**:

```sql
SELECT * FROM case_banking_pj.transactions_bronze;
```

---

## Etapa 2 — Criação da Tabela Silver (`transactions_silver`)

### Objetivo

A camada **Silver** tem como propósito **padronizar e transformar os dados** brutos da Bronze, convertendo tipos de dados, aplicando regras de negócio e adicionando campos derivados — como o campo booleano `is_activity_transaction_banking`.

---

### 💾 Criação da Estrutura Silver

```sql
CREATE TABLE case_banking_pj.transactions_silver (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY
    COMMENT 'Identificador único da transação (PK)',

  client_id INT UNSIGNED NOT NULL
    COMMENT 'Identificador único do cliente (PJ)',

  month_date_transaction INT NOT NULL
    COMMENT 'Mês em que a transação aconteceu (1,2,3)',

  registration_month_date INT NOT NULL
    COMMENT 'Mês em que o cliente criou a conta (1,2,3)',

  product_type VARCHAR(100) NOT NULL
    COMMENT 'Qual o produto utilizado na transação',

  direction CHAR(3) NOT NULL
    COMMENT 'IN = recurso entrando | OUT = recurso saindo da conta',

  client_action BOOLEAN NOT NULL
    COMMENT 'TRUE = ativa (ação do cliente) | FALSE = passiva (movimento automático)',

  is_approved BOOLEAN NOT NULL
    COMMENT 'TRUE = transação aprovada | FALSE = transação com falha',

  total_value DECIMAL(18,2) NOT NULL
    COMMENT 'Valor movimentado pela transação (em reais)',

  is_activity_transaction_banking BOOLEAN NOT NULL
    COMMENT 'TRUE = transação válida para Banking PJ ativo | FALSE = demais casos'
)
COMMENT='Tabela Silver: transações de Banking PJ padronizadas e tratadas';
```

---

### Explicação da Transformação

A escolha de transformar os dados nessa etapa se deve à necessidade de **assegurar qualidade e consistência**.
Dessa forma:

* Valores numéricos (`client_id`, `total_value`) foram convertidos para tipos adequados (`INT`, `DECIMAL`).
* Campos booleanos (`is_approved`, `client_action`) foram convertidos de `TEXT` para `BOOLEAN`.
* Espaços e caracteres desnecessários foram removidos com funções como `TRIM()` e `REPLACE()`.
* Criou-se a coluna derivada `is_activity_transaction_banking` para identificar transações válidas.

---

### População da Tabela Silver

```sql
INSERT INTO case_banking_pj.transactions_silver (
  client_id, month_date_transaction, registration_month_date, product_type,
  direction, client_action, is_approved, total_value, is_activity_transaction_banking
)
SELECT
  CAST(TRIM(b.client_id) AS UNSIGNED),
  CAST(TRIM(b.month_date_transaction) AS SIGNED),
  CAST(TRIM(b.registration_month_date) AS SIGNED),
  TRIM(b.product_type),
  UPPER(TRIM(b.direction)),
  (LOWER(TRIM(b.client_action))  = 'true'),
  (LOWER(TRIM(b.is_approved))    = 'true'),
  CAST(REPLACE(REPLACE(TRIM(b.total_value), ' ', ''), ',', '.') AS DECIMAL(18,2)),

  -- Banking PJ: ativa + aprovada - aceitação/passivo 
  (
    (LOWER(TRIM(b.is_approved)) = 'true')
    AND (LOWER(TRIM(b.client_action)) = 'true')
    AND (
         b.product_type LIKE 'CARTAO_%'
      OR b.product_type LIKE '%APORTE_MANUAL%'
      OR b.product_type LIKE 'PIX_%'
      OR b.product_type LIKE 'EMISSAO_BOLETO%'
      OR b.product_type LIKE 'PAGAMENTO_BOLETO%'
    )
    AND (
         b.product_type NOT LIKE '%LINK%'
      AND b.product_type NOT LIKE '%RECEIVEMENT%'
      AND b.product_type NOT LIKE '%AUTO%'
      AND b.product_type NOT LIKE '%POS%'
    )
  ) AS is_activity_transaction_banking
  
FROM case_banking_pj.transactions_bronze b;
```

---

### Testes de Validação

```sql
-- Verificação geral
SELECT * FROM case_banking_pj.transactions_silver;

-- Contagem total
SELECT COUNT(*) AS linhas_silver FROM case_banking_pj.transactions_silver;

-- Contagem por Banking PJ ativo
SELECT is_activity_transaction_banking, COUNT(1) AS qtd
FROM case_banking_pj.transactions_silver
GROUP BY is_activity_transaction_banking;
```

---

### Correção de Valores Inválidos

Durante a validação, foi identificado que alguns registros possuíam `registration_month_date = 0`.
Esses valores foram corrigidos substituindo-os pelo **menor mês de transação** (`month_date_transaction`) daquele cliente.

```sql
SET SQL_SAFE_UPDATES = 0;

UPDATE case_banking_pj.transactions_silver s
JOIN (
  SELECT client_id, MIN(month_date_transaction) AS first_month
  FROM case_banking_pj.transactions_silver
  GROUP BY client_id
) f ON f.client_id = s.client_id
SET s.registration_month_date = f.first_month
WHERE s.registration_month_date = 0;

SET SQL_SAFE_UPDATES = 1;
```

---

### Resultado Esperado

| Verificação                                         | Resultado Esperado                  |
| --------------------------------------------------- | ----------------------------------- |
| Total de linhas na Silver                           | Igual ao número de linhas da Bronze |
| Linhas com `is_activity_transaction_banking = TRUE` | 90                                  |
| Linhas com `registration_month_date = 0`            | 0 (corrigidas)                      |

---


