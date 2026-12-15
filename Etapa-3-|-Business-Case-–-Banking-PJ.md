
<h1> Tarefa 3 — Quantidade de Clientes Ativos em Banking por Mês</h1>
<h2> Objetivo da Tarefa 3 </h2>
<p>O enunciado:</p>
<blockquote>
<p>“Crie uma consulta na tabela criada na Tarefa 2 que conte quantos clientes ativos em Banking (<code inline="">is_active_banking</code>) temos em cada mês de referência.”</p>
</blockquote>
<p>Essa etapa tem como objetivo <strong>validar o comportamento mensal dos clientes</strong> que realizaram pelo menos uma transação <strong>ativa de Banking PJ</strong> (conforme o campo booleano <code inline="">is_active_banking</code> gerado na Tarefa 2).</p>
<p>Ou seja, saber <strong>quantos clientes estiveram efetivamente ativos em Banking a cada mês</strong>.</p>
<hr>
<h2> Fonte de Dados</h2>
<p>A consulta utiliza como base a tabela <strong><code inline="">transactions_gold</code></strong>, criada na Tarefa 2.<br>
Essa tabela já contém todas as colunas agregadas por <strong>cliente + mês</strong>, incluindo:</p>
<ul>
<li>
<p><code inline="">client_id</code></p>
</li>
<li>
<p><code inline="">month_date_transaction</code></p>
</li>
<li>
<p><code inline="">is_active_banking</code></p>
</li>
</ul>
<p>Cada linha representa um <strong>cliente em um determinado mês</strong>, com os valores de TPV (<code inline="">total_tpv_in/out_banking</code> e <code inline="">total_tpv_in/out_outros</code>) e a informação de se o cliente foi ativo em Banking naquele período.</p>
<hr>
<h2> Código SQL</h2>
<pre><code class="language-sql">-- Contagem de Clientes ativos em Banking em cada mês
SELECT
  month_date_transaction,
  COUNT(DISTINCT client_id) AS clientes_ativos_mes
FROM case_banking_pj.transactions_gold
WHERE is_active_banking = TRUE
GROUP BY month_date_transaction
ORDER BY month_date_transaction;
</code></pre>
<hr>
<h2> Explicação da Lógica</h2>
<ol>
<li>
<p><strong>FROM <code inline="">transactions_gold</code></strong><br>
Utilizei a tabela gerada na Tarefa 2, que já possui o campo <code inline="">is_active_banking</code> indicando se o cliente esteve ativo naquele mês.</p>
</li>
<li>
<p><strong>WHERE <code inline="">is_active_banking = TRUE</code></strong><br>
Esse filtro garante que apenas os <strong>clientes ativos em Banking PJ</strong> sejam considerados.</p>
</li>
<li>
<p><strong><code inline="">COUNT(DISTINCT client_id)</code></strong><br>
Como cada cliente pode ter mais de uma transação no mesmo mês, o uso do <code inline="">DISTINCT</code> evita duplicidades, retornando apenas <strong>um registro por cliente ativo</strong>.</p>
</li>
<li>
<p><strong><code inline="">GROUP BY month_date_transaction</code></strong><br>
Agrupamos o resultado por mês, para que a contagem mostre <strong>quantos clientes ativos existiram em cada mês de referência</strong>.</p>
</li>
<li>
<p><strong><code inline="">ORDER BY month_date_transaction</code></strong><br>
Ordena os resultados cronologicamente, mantendo a sequência dos meses.</p>
</li>
</ol>
<hr>
<h2> Resultado Esperado</h2>
<p>O resultado da consulta retorna uma <strong>tabela resumida por mês</strong>, como no exemplo:</p>

month_date_transaction | clientes_ativos_mes
-- | --
1 | 9
2 | 13
3 | 18


<hr>
<h2> Interpretação</h2>
<p>Cada valor em <code inline="">clientes_ativos_mes</code> representa a <strong>quantidade de clientes PJ</strong> que:</p>
<ul>
<li>
<p>tiveram <strong>transações aprovadas</strong> de Banking no respectivo mês;</p>
</li>
<li>
<p>e foram classificados como <strong>ativos</strong> (campo <code inline="">is_active_banking = TRUE</code>).</p>
</li>
</ul>
<p>Essa métrica ajuda a compreender a <strong>evolução da base ativa de clientes</strong> ao longo dos meses, servindo como base para as análises de <strong>novos, recorrentes, ativados e reativados</strong> que serão desenvolvidas na Etapa 4.</p>