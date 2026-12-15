<h1> Tarefa 2 — Visão Mensal por Cliente (Tabela Gold Lógica)</h1>
<h2> Objetivo da Tarefa 2</h2>
<p>A Tarefa 2 pede a criação de uma <strong>tabela agregada</strong>, com <strong>1 linha por cliente por mês</strong>, contendo:</p>
<ul>
<li>
<p><code inline="">client_id</code></p>
</li>
<li>
<p><code inline="">registration_month_date</code></p>
</li>
<li>
<p><code inline="">month_date_transaction</code></p>
</li>
<li>
<p><code inline="">total_tpv_in_banking</code></p>
</li>
<li>
<p><code inline="">total_tpv_out_banking</code></p>
</li>
<li>
<p><code inline="">total_tpv_in_outros</code></p>
</li>
<li>
<p><code inline="">total_tpv_out_outros</code></p>
</li>
<li>
<p><code inline="">is_active_banking</code></p>
</li>
</ul>
<p>Ou seja, a partir da tabela tratada (<code inline="">transactions_silver</code>), precisamos construir uma <strong>visão mensal</strong> do comportamento financeiro de cada cliente, separando:</p>
<ul>
<li>
<p>o que é <strong>Banking PJ</strong> (conta digital: Pix, boletos, cartões, cofrinho etc.);</p>
</li>
<li>
<p>do que é <strong>Outros produtos</strong>, ligados à aceitação (maquininha, link de pagamento).</p>
</li>
</ul>
<p>A query abaixo resolve isso, usando <strong>CTEs</strong> para organizar o raciocínio.</p>
<hr>
<h2> Visão geral da solução</h2>
<p>A lógica foi dividida em 4 blocos principais:</p>
<ol>
<li>
<p><strong><code inline="">banking_pj</code></strong> → filtra apenas transações de Banking PJ (já aprovadas) na Silver.</p>
</li>
<li>
<p><strong><code inline="">banking_aggregate</code></strong> → agrega por cliente + mês e calcula <code inline="">total_tpv_in_banking</code>, <code inline="">total_tpv_out_banking</code> e <code inline="">is_active_banking</code>.</p>
</li>
<li>
<p><strong><code inline="">outher</code></strong> → filtra as transações de “outros” produtos (<code inline="">LINK_DE_PAGAMENTO_SALE</code>, <code inline="">POS_SALE</code>).</p>
</li>
<li>
<p><strong><code inline="">out_agrregate</code></strong> → agrega as transações “outros” por cliente + mês, gerando <code inline="">total_tpv_in_outros</code> e <code inline="">total_tpv_out_outros</code>.</p>
</li>
</ol>
<p>No final, a query faz um <strong><code inline="">LEFT JOIN</code></strong> entre o agregado de Banking (<code inline="">banking_aggregate</code>) e o agregado de Outros (<code inline="">out_agrregate</code>), para montar a visão final da Tarefa 2.</p>
<hr>
<h2> Código completo da Tarefa 2</h2>
<pre><code class="language-sql">WITH
banking_pj AS (
  SELECT
    client_id,
    month_date_transaction,
    registration_month_date,
    direction,
    total_value,
    is_activity_transaction_banking
  FROM case_banking_pj.transactions_silver
  WHERE
    is_approved = TRUE
    AND product_type IN (
      'EMISSAO_BOLETO',
      'PAGAMENTO_BOLETO',
      'CARTAO_CREDITO',
      'CARTAO_DEBITO',
      'COFRINHO_APORTE_MANUAL',
      'COFRINHO_RESGATE_AUTO',
      'PIX_SALE',
      'PIX_TRANSFER_KEY',
      'PIX_TRANSFER_KEY_RECEIVEMENT'
    )
),

banking_aggregate AS (
  SELECT
    client_id,
    month_date_transaction,
    MIN(registration_month_date) AS registration_month_date,
    SUM(CASE WHEN direction = 'IN'  THEN total_value ELSE 0 END) AS total_tpv_in_banking,
    SUM(CASE WHEN direction = 'OUT' THEN total_value ELSE 0 END) AS total_tpv_out_banking,
    MAX(CASE WHEN is_activity_transaction_banking = TRUE THEN 1 ELSE 0 END) AS is_active_banking
  FROM banking_pj
  GROUP BY client_id, month_date_transaction
),

outher AS (
  SELECT
    client_id,
    month_date_transaction,
    registration_month_date,
    direction,
    total_value
  FROM case_banking_pj.transactions_silver
  WHERE
    is_approved = TRUE
    AND product_type IN ('LINK_DE_PAGAMENTO_SALE','POS_SALE')
),

out_agrregate AS (
  SELECT
    client_id,
    month_date_transaction,
    MIN(registration_month_date) AS registration_month_date,
    SUM(CASE WHEN direction = 'IN'  THEN total_value ELSE 0 END) AS total_tpv_in_outros,
    SUM(CASE WHEN direction = 'OUT' THEN total_value ELSE 0 END) AS total_tpv_out_outros
  FROM outher
  GROUP BY client_id, month_date_transaction
)

SELECT
  b.client_id,
  b.month_date_transaction,
  b.registration_month_date,
  b.total_tpv_in_banking,
  b.total_tpv_out_banking,
  COALESCE(o.total_tpv_in_outros,  0) AS total_tpv_in_outros,
  COALESCE(o.total_tpv_out_outros, 0) AS total_tpv_out_outros,
  b.is_active_banking
FROM banking_aggregate b
LEFT JOIN out_agrregate o
  ON o.client_id = b.client_id
 AND o.month_date_transaction = b.month_date_transaction
ORDER BY b.month_date_transaction, b.client_id;
</code></pre>
<hr>
<h2> Explicação passo a passo</h2>
<h3> 1 CTE <code inline="">banking_pj</code> — filtrando as transações de Banking</h3>
<pre><code class="language-sql">banking_pj AS (
  SELECT
    client_id,
    month_date_transaction,
    registration_month_date,
    direction,
    total_value,
    is_activity_transaction_banking
  FROM case_banking_pj.transactions_silver
  WHERE
    is_approved = TRUE
    AND product_type IN (
      'EMISSAO_BOLETO',
      'PAGAMENTO_BOLETO',
      'CARTAO_CREDITO',
      'CARTAO_DEBITO',
      'COFRINHO_APORTE_MANUAL',
      'COFRINHO_RESGATE_AUTO',
      'PIX_SALE','PIX_TRANSFER_KEY',
      'PIX_TRANSFER_KEY_RECEIVEMENT'
    )
),
</code></pre>
<p><strong>O que faz:</strong></p>
<ul>
<li>
<p>Parte da tabela <strong>Silver</strong> (<code inline="">transactions_silver</code>);</p>
</li>
<li>
<p>Filtra <strong>apenas transações aprovadas</strong> (<code inline="">is_approved = TRUE</code>);</p>
</li>
<li>
<p>Considera <strong>produtos de Banking PJ</strong>, conforme definição do case:</p>
<ul>
<li>
<p>boletos (emissão/pagamento),</p>
</li>
<li>
<p>cartões (débito / crédito),</p>
</li>
<li>
<p>cofrinho (aporte / resgate auto),</p>
</li>
<li>
<p>Pix (venda / transferência / recebimento por chave).</p>
</li>
</ul>
</li>
<li>
<p>Mantém as colunas necessárias para agregação:</p>
<ul>
<li>
<p><code inline="">client_id</code>, <code inline="">month_date_transaction</code>, <code inline="">registration_month_date</code>,</p>
</li>
<li>
<p><code inline="">direction</code> (IN/OUT), <code inline="">total_value</code>,</p>
</li>
<li>
<p><code inline="">is_activity_transaction_banking</code> (vinda da Silver).</p>
</li>
</ul>
</li>
</ul>
<p> <strong>Resumo:</strong> é o “subconjunto Banking PJ” da Silver, limpo e pronto pra agregar.</p>
<hr>
<h3> 2 CTE <code inline="">banking_aggregate</code> — agregando por cliente e mês</h3>
<pre><code class="language-sql">banking_aggregate AS (
  SELECT
    client_id,
    month_date_transaction,
    MIN(registration_month_date) AS registration_month_date,
    SUM(CASE WHEN direction = 'IN'  THEN total_value ELSE 0 END) AS total_tpv_in_banking,
    SUM(CASE WHEN direction = 'OUT' THEN total_value ELSE 0 END) AS total_tpv_out_banking,
    MAX(CASE WHEN is_activity_transaction_banking = TRUE THEN 1 ELSE 0 END) AS is_active_banking
  FROM banking_pj
  GROUP BY client_id, month_date_transaction
),
</code></pre>
<p><strong>Colunas:</strong></p>
<ul>
<li>
<p><code inline="">client_id</code> + <code inline="">month_date_transaction</code> → chave da agregação (1 linha por cliente/mês).</p>
</li>
<li>
<p><code inline="">MIN(registration_month_date)</code> → garante <strong>o mês de cadastro do cliente</strong> (caso o registro se repita em várias linhas daquele mês).</p>
</li>
<li>
<p><code inline="">SUM(CASE WHEN direction = 'IN' THEN total_value ELSE 0 END)</code></p>
<ul>
<li>
<p>Soma todos os valores cuja direção é <code inline="">IN</code>,</p>
</li>
<li>
<p>Resultado vai para <code inline="">total_tpv_in_banking</code>.</p>
</li>
</ul>
</li>
<li>
<p><code inline="">SUM(CASE WHEN direction = 'OUT' THEN total_value ELSE 0 END)</code></p>
<ul>
<li>
<p>Soma todas as saídas <code inline="">OUT</code>,</p>
</li>
<li>
<p>Resultado vai para <code inline="">total_tpv_out_banking</code>.</p>
</li>
</ul>
</li>
<li>
<p><code inline="">MAX(CASE WHEN is_activity_transaction_banking = TRUE THEN 1 ELSE 0 END)</code></p>
<ul>
<li>
<p>Se <strong>pelo menos uma</strong> transação de Banking no mês for ativa,</p>
</li>
<li>
<p>o <code inline="">MAX</code> será <code inline="">1</code> → interpretado como <code inline="">is_active_banking = TRUE</code>.</p>
</li>
<li>
<p>Se nenhuma transação ativa, o máximo será <code inline="">0</code> → <code inline="">FALSE</code>.</p>
</li>
</ul>
</li>
</ul>
<p> <strong>Resumo:</strong> esta CTE traz as métricas de Banking pedidas na Tarefa 2:</p>
<ul>
<li>
<p><code inline="">total_tpv_in_banking</code></p>
</li>
<li>
<p><code inline="">total_tpv_out_banking</code></p>
</li>
<li>
<p><code inline="">is_active_banking</code></p>
</li>
</ul>
<p>com 1 linha por cliente/mês.</p>
<hr>
<h3> 3 CTE <code inline="">outher</code> — filtrando “outros” produtos</h3>
<pre><code class="language-sql">outher AS (
  SELECT
    client_id,
    month_date_transaction,
    registration_month_date,
    direction,
    total_value
  FROM case_banking_pj.transactions_silver
  WHERE
    is_approved = TRUE
    AND product_type IN ('LINK_DE_PAGAMENTO_SALE','POS_SALE')
),
</code></pre>
<p><strong>O que faz:</strong></p>
<ul>
<li>
<p>Também parte da <code inline="">transactions_silver</code>;</p>
</li>
<li>
<p>Filtra <strong>apenas transações aprovadas</strong> (<code inline="">is_approved = TRUE</code>);</p>
</li>
<li>
<p>Considera <strong>produtos de aceitação</strong>:</p>
<ul>
<li>
<p><code inline="">LINK_DE_PAGAMENTO_SALE</code></p>
</li>
<li>
<p><code inline="">POS_SALE</code> (maquininha).</p>
</li>
</ul>
</li>
</ul>
<p> <strong>Resumo:</strong> esse bloco isola o mundo de “Outros” produtos, fora do Banking PJ direto da conta.</p>
<hr>
<h3> 4 CTE <code inline="">out_agrregate</code> — agregando “Outros” por cliente e mês</h3>
<pre><code class="language-sql">out_agrregate AS (
  SELECT
    client_id,
    month_date_transaction,
    MIN(registration_month_date) AS registration_month_date,
    SUM(CASE WHEN direction = 'IN'  THEN total_value ELSE 0 END) AS total_tpv_in_outros,
    SUM(CASE WHEN direction = 'OUT' THEN total_value ELSE 0 END) AS total_tpv_out_outros
  FROM outher
  GROUP BY client_id, month_date_transaction
)
</code></pre>
<p><strong>Colunas calculadas:</strong></p>
<ul>
<li>
<p><code inline="">total_tpv_in_outros</code>  → soma de entradas <code inline="">IN</code> para produtos de aceitação;</p>
</li>
<li>
<p><code inline="">total_tpv_out_outros</code> → soma de saídas <code inline="">OUT</code> para esses mesmos produtos;</p>
</li>
<li>
<p><code inline="">MIN(registration_month_date)</code> → mantém o mês de cadastro do cliente.</p>
</li>
</ul>
<p> <strong>Resumo:</strong> essa CTE gera os campos:</p>
<ul>
<li>
<p><code inline="">total_tpv_in_outros</code></p>
</li>
<li>
<p><code inline="">total_tpv_out_outros</code></p>
</li>
</ul>
<p>que aparecem no enunciado da Tarefa 2.</p>
<hr>
<h3> 5 SELECT final — juntando Banking + Outros</h3>
<pre><code class="language-sql">SELECT
  b.client_id,
  b.month_date_transaction,
  b.registration_month_date,
  b.total_tpv_in_banking,
  b.total_tpv_out_banking,
  COALESCE(o.total_tpv_in_outros,  0) AS total_tpv_in_outros,
  COALESCE(o.total_tpv_out_outros, 0) AS total_tpv_out_outros,
  b.is_active_banking
FROM banking_aggregate b
LEFT JOIN out_agrregate o
  ON o.client_id = b.client_id
 AND o.month_date_transaction = b.month_date_transaction
ORDER BY b.month_date_transaction, b.client_id;
</code></pre>
<p><strong>Pontos importantes:</strong></p>
<ul>
<li>
<p>A base do SELECT é <code inline="">banking_aggregate b</code>.</p>
<ul>
<li>
<p>Isso garante que <strong>só entra cliente/mês que aparece em Banking</strong>.</p>
</li>
</ul>
</li>
<li>
<p><code inline="">LEFT JOIN</code> com <code inline="">out_agrregate</code>:</p>
<ul>
<li>
<p>Junta os valores de “Outros” quando existirem;</p>
</li>
<li>
<p>Se não houver transação de “Outros” naquele cliente/mês, as colunas vêm <code inline="">NULL</code>.</p>
</li>
</ul>
</li>
<li>
<p><code inline="">COALESCE(o.total_tpv_in_outros, 0)</code> e <code inline="">COALESCE(o.total_tpv_out_outros, 0)</code>:</p>
<ul>
<li>
<p>Substituem <code inline="">NULL</code> por <code inline="">0</code>,</p>
</li>
<li>
<p>o que faz sentido para métricas financeiras (ausência de transação = valor 0).</p>
</li>
</ul>
</li>
</ul>

<h3> Como o resultado se conecta com o enunciado da Tarefa 2</h3>
<p>Ao final, cada <strong>linha</strong> do resultado representa um <strong>cliente em um mês de referência</strong>, e cada <strong>coluna</strong> abaixo traz o que foi pedido no enunciado:</p>

Coluna | Descrição / Origem
-- | --
client_id | Identificador único do cliente. Vem da CTE banking_aggregate.
registration_month_date | Mês em que o cliente abriu a conta. Vem de MIN(registration_month_date) por cliente/mês.
month_date_transaction | Mês de referência das transações. Vem da CTE banking_aggregate.
total_tpv_in_banking | Soma dos valores com direction = 'IN' em produtos de Banking PJ.
total_tpv_out_banking | Soma dos valores com direction = 'OUT' em produtos de Banking PJ.
total_tpv_in_outros | Soma das entradas (IN) em produtos que não são de Banking PJ (ex: POS, link).
total_tpv_out_outros | Soma das saídas (OUT) em produtos que não são de Banking PJ.
is_active_banking | Flag booleana indicando se o cliente foi ativo em Banking no mês (derivada de is_activity_transaction_banking).
