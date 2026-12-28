# **Indice em SQL**

Um indice é uma estrutura de dados externa das tabelas que permite acessar dados com valores especificos de uma coluna (ou combinacoes de varias colunas em tuplas) de forma bem mais rapida, por exemplo, um indice da coluna user_id na tabela vendas nos permite acessar todas as vendas de um user_id=42 de forma muito mais eficiente que passar por todas as linhas e pegar apenas as com valor = 42. Para isso acontecer precisamos definir uma chave de indice que pode ser uma unica coluna como user_id, ou pode ser composta como (user_id, classe de item), a ideia é que usando essa estrutura conseguimos acessar colunas com uma chave especifica de forma mais eficiente a custo de mais disco. O maior tradeoff de um indice que acelera SELECT e ordenacoes é que precisamos manter uma estrutura externa que irá gastar mais memória secundaria e que deixara operacoes como UPDATE, DELETE e INSERT pois temos que sempre atualizar a estrutura externa.

Algumas estruturas de dados externas comuns sao:

- *B-Tree / B+Tree:* mantém chaves ordenadas; suporta igualdade, faixas (BETWEEN, >) e ordenação, com custo logarítmico em blocos/páginas.
  - O custo vem de 2 fatores:
    1. O número de registros / chaves indexadas ($N$), entra dentro do logaritmo (quanto mais linhas, maior o $N$).
    2. O fator de ramificação / fanout ($B$ ou $m$), é a base do logaritmo (quantos filhos cada nó consegue apontar).

    Logo a maioria das operacoes aqui é proxima de $O(\log_B N)$


- *Hash index:* mapeia por função de hash para igualdade exata (=) em tempo médio próximo de $O(1)$, sem suporte a faixas ou ORDER BY

# **Ordem lógica de execução**

0. Essa ordem define o padrão lógico (semântico) por causa do caráter declarativo do SQL; o otimizador pode alterar a execução física desde que o resultado seja equivalente.

1. **FROM:** Define a origem das linhas (tabelas, subconsultas ou CTEs).
   - `JOIN` combina origens e depende do algoritmo físico:
     - Nested Loop bruto: até O(N * M) sem apoio.
     - Hash Join: tabela hash (em regra em memória; disco só se estourar o limite) para casar em ~O(N + M).
     - Merge Join: se ambas estiverem ordenadas na chave do ON (ex.: via índice), faz o merge em O(N + M) (com ressalva para muitas duplicatas); se não estiverem, soma o custo de ordenar antes.

2. **WHERE:** Filtra linhas por igualdade, faixas ou desigualdades.
   - Sem índice: O(N).
   - Com B-Tree: busca inicial em O(log_B N), somando o custo das K linhas/páginas retornadas (e eventual acesso à tabela).
   - Com Hash Index: focado em igualdade (=) em tempo médio próximo de O(1).

3. **GROUP BY:** Agrupa por chave simples/composta e gera uma linha por grupo com agregações.
   - Sem índice/pré-ordem: ordenação/agrupamento típico em O(N log N) mas com B-Tree pode evitar ordenação externa e virar O(N)
   - Hash Aggregate em memória, em que agrupamos usando hash e depois calculamos para as linhas de cada chave O(N)

4. **HAVING:** Filtra os grupos formados.
    - O(G) sendo G o numero de grupos formados  

5. **SELECT:** Projeta colunas, conclui agregações e avalia *window functions*.
   - Seleciona/calcula as expressões definidas (evitando duplicar "colunas").
   - Referencia os agregados (`SUM`, `COUNT`, `AVG`) ja calculados e calcula combinacoes deles 
   - Avalia *window functions* (`OVER (...)`) após as agregações: em geral $O(M \log M)$ por causa do particionamento/ordenação, ou $O(M)$ se a ordem já estiver disponível.

6. **DISTINCT:** Remove linhas duplicadas (quando especificado).
7. **ORDER BY:** Ordena o resultado final (e pode reutilizar ordem de índice quando compatível).
8. **LIMIT / OFFSET:** Recorta a fatia final retornada.

# **Clausulas e como usar**

## **FROM**

FROM é a etapa de criação de tabelas temporárias, recuperação de tabelas e execução de JOINs

### **CTEs**

Para criar tabelas temporarias e deixar a query bem mais legivel a sintaxe é:

```sql
WITH 

tabela1 AS (
  query
),

tabela2 AS (
  query
),
...
```

```sql
WITH 

max_stocks AS (

  SELECT 
    ticker,
    TO_CHAR(date, 'Mon-YYYY') AS mth,
    open,
    ROW_NUMBER() OVER (PARTITION BY ticker ORDER BY open DESC) AS rank_
  FROM 
    stock_prices
),

min_stocks AS (

  SELECT 
    ticker,
    TO_CHAR(date, 'Mon-YYYY') AS mth,
    open,
    ROW_NUMBER() OVER (PARTITION BY ticker ORDER BY open ASC) AS rank_
  FROM 
    stock_prices
)

SELECT 
  max_.ticker,
  max_.mth,
  max_.open,
  min_.mth,
  min_.open
FROM
  max_stocks AS max_ JOIN min_stocks AS min_ ON max_.ticker = min_.ticker
WHERE
  max_.rank_ = 1 AND min_.rank_ = 1
```

### **JOIN (INNER)**

table1 as t1 JOIN table2 as t2 ON t1.id = t2.id -> O join padrão é o INNER JOIN em que casamos cada linha de uma tabela com seu respectivo par de mesmo id (ou ids) na outra tabela. Se não existir correspondencia a linha na tabela resultado não é criada (ignorado). 

```sql
SELECT 
  u.city,
  SUM(CASE WHEN t.status = 'Completed' THEN 1 ELSE 0 END) AS total_orders
FROM 
  trades AS t JOIN users AS u ON 
  u.user_id = t.user_id
GROUP BY 
  u.city
ORDER BY
  total_orders DESC
LIMIT 3
```
```sql
SELECT 
  ROUND(
    100 * COUNT(
      CASE 
        WHEN c_inf.country_id != r_inf.country_id THEN r_inf.country_id
        ELSE NULL
      END
    )::DECIMAL
    /
    COUNT(r_inf.country_id)
  ,1)
FROM 
  (phone_calls AS pc JOIN phone_info AS c_inf ON c_inf.caller_id = pc.caller_id) 
  JOIN phone_info AS r_inf ON pc.receiver_id = r_inf.caller_id
```

```sql
WITH

qualified_users AS (
  SELECT 
    o.user_id,
    SUM(o.amount) AS total
  FROM 
    orders AS o 
  WHERE 
    EXTRACT(YEAR FROM o.order_date) = 2026 AND 
    o.status = 'completed'
  GROUP BY 
    o.user_id
  HAVING
    COUNT(*) >= 2
)

SELECT 
  city,
  COUNT(user_id) AS total_users,
  AVG(total) AS avg_total
FROM users AS u INNER JOIN qualified_users AS q ON u.user_id = q.user_id
GROUP BY city
```

### **SELF JOIN**

Faz join de uma tabela com ela mesma. È util para comparar coisas dentro da mesma tabela (como tipos diferentes de funcioários).

```sql
SELECT 
  e.employee_id,
  e.name
FROM 
  employee AS e
INNER JOIN employee AS m 
  ON e.manager_id = m.employee_id 
WHERE 
  e.salary > m.salary;  
```        

```sql
SELECT 
    e.employee_name,
    e.salary AS employee_salary,
    m.employee_name AS manager_name,
    m.salary AS manager_salary,
    e.department
FROM employees AS e
INNER JOIN employees AS m
    ON e.manager_id = m.employee_id
WHERE
    e.salary < m.salary;
```

### **CROSS JOIN**

Faz produto cartesiano entre duas tabelas (se uma tem 2 linhas e outra 3, o resultado é uma com 2x3=6). Util para agregar CTEs pequenas com valor escalar unico como por exemplo uma tabela de uma linha e coluna com um unico valor.

```sql
WITH distinct_categories AS (
  SELECT 
    COUNT(DISTINCT product_category) AS total_categories
  FROM 
    products
)

SELECT 
  cc.customer_id
FROM 
  customer_contracts AS cc
JOIN 
  products AS p ON cc.product_id = p.product_id
CROSS JOIN 
  distinct_categories AS dc
GROUP BY 
  cc.customer_id, 
  dc.total_categories
HAVING 
  COUNT(DISTINCT p.product_category) = dc.total_categories;
```

### **LEFT JOIN**

Trás todos que satisfazerem a junção no ON + todos que não satisfazerem da tabela da esquerda do ON (com null)

```sql
WITH 

spend_by_year AS (
  SELECT
    EXTRACT(YEAR FROM transaction_date) AS year_,
    product_id,
    SUM(spend) AS total_spend
  FROM 
    user_transactions
  GROUP BY 
    EXTRACT(YEAR FROM transaction_date), 
    product_id
)


SELECT 
  curr.year_,
  curr.product_id,
  curr.total_spend AS curr_spend, 
  last_year.total_spend AS last_spend,
  ROUND(100.0 *
    (curr.total_spend - last_year.total_spend) 
    /
    last_year.total_spend
  ,2)
FROM 
  spend_by_year AS curr LEFT JOIN spend_by_year AS last_year 
  ON 
    curr.product_id = last_year.product_id AND
    curr.year_ = last_year.year_ + 1
ORDER BY
  product_id,
  curr.year_ ASC
```

```sql
SELECT
  d.driver_id,
  d.driver_name,
  COALESCE(COUNT(DISTINCT r.ride_id), 0) AS count
FROM
  drivers AS d LEFT JOIN rides as r ON d.driver_id = r.driver_id
GROUP BY
  d.driver_id,
  d.driver_name
```

```sql
WITH converted_users AS (
    SELECT DISTINCT
        o.user_id
    FROM orders AS o
    WHERE
        o.status = 'completed' AND
        EXTRACT(YEAR FROM o.order_date) = 2026
)

SELECT
    u.city,
    COUNT(*) AS total_users,
    COUNT(c.user_id) AS users_with_orders,
    COUNT(*) - COUNT(c.user_id) AS users_without_orders,
    COUNT(c.user_id)::DECIMAL / COUNT(*) AS conversion_rate
FROM users AS u
LEFT JOIN converted_users AS c
    ON u.user_id = c.user_id
WHERE
    EXTRACT(YEAR FROM u.signup_date) = 2026
GROUP BY
    u.city;
```

```sql
WITH 

c_drivers AS (
  SELECT 
    * 
  FROM 
    drivers
  WHERE 
    signup_date < '2026-09-01'
),

active_drivers AS (
  SELECT 
    driver_id,
    SUM(t.fare)
  FROM  
    c_drivers as c INNER JOIN trips AS t ON c.driver_id = t.driver_id
  WHERE 
    t.status = 'completed' AND
    DATE_TRUNC('month', t.trip_date) = '2026-08-01'
  GROUP BY 
    driver_id
  HAVING 
    COUNT(*) >= 2
),

driver_status AS (
    SELECT
        c.driver_id,
        c.city,
        a.total_revenue,
        CASE
            WHEN a.driver_id IS NOT NULL THEN 1
            ELSE 0
        END AS is_active
    FROM c_drivers AS c
    LEFT JOIN active_drivers AS a
        ON c.driver_id = a.driver_id
)

SELECT
    city,
    COUNT(*) AS total_drivers,
    SUM(is_active) AS active_drivers,
    COUNT(*) - SUM(is_active) AS inactive_drivers,
    AVG(total_revenue) AS avg_revenue_per_active_driver
FROM driver_status
GROUP BY city;

```

```sql
WITH

riders26 AS (
  SELECT 
    * 
  FROM 
    riders
  WHERE
    EXTRACT(YEAR FROM signup_date) = 2026
),

repeat_riders AS (
  SELECT 
    r.rider_id,
    SUM(fare) AS total_spend
  FROM 
    riders26 AS r INNER JOIN trips AS t ON r.rider_id = t.rider_id
  WHERE 
    t.status = 'completed' AND
    EXTRACT(YEAR FROM trip_date) = 2026
  GROUP BY
    r.rider_id
  HAVING 
    COUNT(trip_id) >= 2
)


SELECT 
  r.city,
  COUNT(r.rider_id) AS total_riders,
  COUNT(rp.rider_id) AS repeated_riders,
  ROUND(COUNT(rp.rider_id)::DECIMAL / COUNT(r.rider_id), 2) AS repeat_rate,
  AVG(rp.total_spend) AS avg_spend
FROM 
  riders26 AS r LEFT JOIN repeat_riders AS rp ON r.rider_id = rp.rider_id
GROUP BY 
  r.city

```

### **RIGHT JOIN**


```sql
WITH 

count_by_employee AS (
  SELECT 
    e.employee_id,
    COALESCE(COUNT(DISTINCT q.query_id),0) AS count_
  FROM 
    queries AS q RIGHT JOIN employees AS e 
  ON 
    q.employee_id = e.employee_id AND
    (query_starttime < '2023-10-01' AND 
    query_starttime >= '2023-07-01') 
  GROUP BY 
    e.employee_id
)

SELECT 
  count_,
  COUNT(*)
FROM 
  count_by_employee
GROUP BY
  count_
ORDER BY
  count_ ASC
```

Trás todos que satisfazerem a junção no ON + todos que não satisfazerem da tabela da direita do ON (com null)

### **FULL OUTER JOIN**

Trás todos que satisfazerem a junção no ON + todos que não satisfazerem da tabela da direita do ON (com null) e todos que não satisfazerem da tabela da esquerda do ON (com null)


```sql
WITH 

week_count AS (
  SELECT 
    w.user_id,
    w.song_id,
    COUNT(*) AS w_song_plays
  FROM 
      songs_weekly AS w
  WHERE
    DATE(w.listen_time) < '2022-08-05'
  GROUP BY
    w.user_id,
    w.song_id
)


SELECT 
  COALESCE(wc.user_id, h.user_id),
  COALESCE(wc.song_id, h.song_id),
  COALESCE(h.song_plays,0) + COALESCE(wc.w_song_plays,0) AS song_plays
FROM 
    week_count AS wc 
  FULL OUTER JOIN 
    songs_history AS h 
  ON 
    wc.user_id = h.user_id AND
    wc.song_id = h.song_id
ORDER BY
  song_plays DESC
```

## **WHERE**

Filtra linhas antes de qualquer agregação, ou seja, trabalha nas linhas coletadas pelo FROM.

```sql
SELECT
  p.part, 
  p.assembly_step
FROM 
  parts_assembly AS p
WHERE 
  p.finish_date IS NULL
```

### **IS / IN** 

- IS é reservado para nulos e booleanos (IS NULL, IS NOT NULL)
- IN é usado para verificar se existe dentro de um vetor (IN (1,2,3))
  
### **EXISTS**

Verifica se existe pelo menos uma linha na subconsulta e retorna booleano. 

```sql
SELECT 
  e.employee_id,
  e.name
FROM 
  employee AS e
WHERE 
  EXISTS(
    SELECT
      1
    FROM
      employee AS e2
    WHERE 
      e.manager_id = e2.employee_id AND
      e.salary > e2.salary
  )
```

```sql
SELECT 
  p.page_id
FROM
  pages as p 
WHERE 
  NOT EXISTS(
    SELECT
      *
    FROM 
      page_likes AS pl
    WHERE 
      p.page_id = pl.page_id
  )
ORDER BY 
  p.page_id
ASC 
```

## **GROUP BY**

Agrupa as linhas de acordo com colunas especificadas. Todas as colunas que estiverem no SELECT e não forem uma agregação (media, max...) precisam também estar no GROUP BY mas todas as colunas que estiverem no GROUP BY não necessáriamente precisam estar no SELECT.

```sql
WITH tweets_p_user AS (
  SELECT
    t.user_id,  
    COUNT(DISTINCT t.tweet_id) AS tweet_n
  FROM 
    tweets AS t 
  WHERE 
    '1/1/2022' <= t.tweet_date AND t.tweet_date  < '1/1/2023'
  GROUP BY
    t.user_id
)

SELECT 
  tweet_n AS tweet_bucket,
  COUNT(user_id) AS users_num
FROM 
  tweets_p_user
GROUP BY
  tweet_n
```


### **Agregação Condicional**

Funciona da seguinte forma podendo aninhas varias preposições WHEN-THEN. Pode ser usado em funções de agregação como SUM e COUNT mas se for usado com COUNT o else precisa ser NULL para não contar a linha.

CASE WHEN condição1 THEN oq-fazer1 WHEN condição2 THEN oq-fazer2 ELSE oq-fazer-se-nenhuma-condição-verdadeira END.

Além disso, não funciona apenas em agregações mas para linhas normais tbm.

```sql
SELECT
  DATE_TRUNC('month', ride_date) AS month,
  COALESCE(AVG(CASE WHEN city = 'Sao Paulo' THEN fare_amount END), 0) AS sao_paulo,
  COALESCE(AVG(CASE WHEN city = 'Rio de Janeiro' THEN fare_amount END), 0) AS rio_de_janeiro,
  COALESCE(AVG(CASE WHEN city = 'Belo Horizonte' THEN fare_amount END), 0) AS belo_horizonte,
  COALESCE(AVG(CASE WHEN city = 'Curitiba' THEN fare_amount END), 0) AS curitiba
FROM rides
GROUP BY DATE_TRUNC('month', ride_date)
ORDER BY month;
```

```sql
WITH 

counts AS (
SELECT 
  city,
  COUNT(ride_id) as total_rides,
  COUNT(
    CASE 
      WHEN rating = 5 THEN ride_id
      ELSE NULL
    END
  ) AS five_star_rides
FROM 
  rides
GROUP BY
  city
)

SELECT 
  *,
  ROUND(
    100.0 * (five_star_rides::DECIMAL / total_rides)
  ,1) AS pct_five_star
FROM 
  counts
```

```sql
SELECT 
  SUM(CASE WHEN v.device_type = 'laptop' THEN 1 ELSE 0 END) AS laptop_views,
  SUM(CASE WHEN v.device_type = 'phone' OR v.device_type = 'tablet' THEN 1 ELSE 0 END) AS mobile_views
FROM
  viewership AS v
```
```sql
SELECT
  t.account_id,
  SUM(
  CASE 
    WHEN t.transaction_type = 'Deposit' THEN t.amount 
    WHEN t.transaction_type = 'Withdrawal' THEN -t.amount 
    ELSE 0
  END
  ) 
FROM 
  transactions AS t 
GROUP BY
  t.account_id
```
```sql
SELECT
  e.app_id,
  ROUND(
    100.0 * SUM(CASE WHEN e.event_type = 'click' THEN 1 ELSE 0 END) 
    / 
    SUM(CASE WHEN e.event_type = 'impression' THEN 1 ELSE 0 END)
  , 2) AS ctr
FROM
  events AS e
WHERE
  e.timestamp >= '2022/01/01' AND e.timestamp < '2023/01/01'
GROUP BY  
  e.app_id;
```

```sql
SELECT 
  age_.age_bucket, 
  ROUND(100.0 *
    SUM(
      CASE 
        WHEN a.activity_type = 'send' THEN a.time_spent 
        ELSE 0 
      END) / 
    SUM(
      CASE 
        WHEN a.activity_type = 'send' OR a.activity_type = 'open' THEN a.time_spent 
        ELSE 0 
      END),2) AS send_perc,
  ROUND(100.0*
    SUM(
    CASE 
      WHEN a.activity_type = 'open' THEN a.time_spent 
      ELSE 0 
    END) / 
  SUM(
    CASE 
      WHEN a.activity_type = 'send' OR a.activity_type = 'open' THEN a.time_spent 
      ELSE 0 
    END),2) AS open_perc
FROM 
  activities AS a JOIN age_breakdown AS age_ 
  ON a.user_id = age_.user_id
GROUP BY
  age_.age_bucket
```
```sql
WITH 

numbered_orders AS (
  SELECT
    *, 
    ROW_NUMBER() OVER() AS row_n
  FROM
    orders
)

SELECT 
  (CASE 
    WHEN row_n % 2 != 0 THEN COALESCE(LEAD(order_id,1) OVER(), order_id)
    WHEN row_n % 2 = 0 THEN LAG(order_id,1) OVER()
  END) AS new_id,
  item
FROM 
  numbered_orders
ORDER BY
  new_id
```

```sql
SELECT 
  driver_id,
  COUNT(ride_id),
  100 *(
    COUNT(
      CASE
        WHEN rating < 3 THEN rating
        ELSE NULL
      END
    )::DECIMAL
    /
    COUNT(rating)
  )

FROM
  rides
GROUP BY 
  driver_id

```

## **HAVING** 

Filtragem que acontece após o agrupamento. Se agrupamos por candidato_id e tiramos uma média de todas as linhas agrupadas desses candidato_id agora podemos filtrar candidatos pela media calculada.

```sql
WITH 

calls_by_holder AS (
  SELECT 
    policy_holder_id
  FROM 
    callers
  GROUP BY 
    policy_holder_id
  HAVING 
    COUNT(case_id) > 2
)

SELECT
  COUNT(*)
FROM 
  calls_by_holder 
```

```sql
SELECT 
  c.candidate_id
FROM 
  candidates AS c
WHERE 
  c.skill IN ('Python','Tableau','PostgreSQL')
GROUP BY
  c.candidate_id
HAVING 
  COUNT(DISTINCT c.skill) = 3
ORDER BY
  c.candidate_id
ASC;
```
```sql
WITH companies_rep AS (SELECT
  jl.company_id
FROM 
  job_listings AS jl
GROUP BY
  jl.company_id,
  jl.title,
  jl.description
HAVING
  COUNT(*) > 1
)
  
SELECT 
  COUNT(DISTINCT company_id)
FROM 
  companies_rep
```



## **SELECT**

### **UNION e UNION ALL**

UNION junta as linhas de 2 consultas e remove as linhas duplicadas. UNION ALL junta sem remover duplicatas  

```sql
WITH spec_batch AS (
  SELECT
    item_type,
    COUNT(*) AS batch_itens,
    SUM(square_footage) AS batch_size
  FROM 
    inventory
  GROUP BY 
    item_type
),

prime_used AS (
  SELECT
    item_type,
    TRUNC(500000 / batch_size) * batch_itens AS item_count,
    MOD(500000, batch_size) AS resto
  FROM 
    spec_batch 
  WHERE 
    item_type = 'prime_eligible'
),

non_prime AS (
  SELECT 
    sb.item_type,
    TRUNC(pu.resto / sb.batch_size) * sb.batch_itens AS item_count
  FROM 
    prime_used AS pu 
    CROSS JOIN spec_batch AS sb
  WHERE 
    sb.item_type = 'not_prime'
)

SELECT item_type, item_count FROM prime_used
UNION 
SELECT item_type, item_count FROM non_prime;
```

### **INTERSECT** 

Operador de conjuntos que pega a interseção de linhas entre N consultas, ou seja, SELECTs distintos.

```sql
SELECT 
  c.candidate_id
FROM 
  candidates AS c
WHERE 
  c.skill = 'Python'
  
INTERSECT

SELECT 
  c.candidate_id
FROM 
  candidates AS c
WHERE 
  c.skill = 'Tableau'

INTERSECT

SELECT 
  c.candidate_id
FROM 
  candidates AS c
WHERE 
  c.skill = 'PostgreSQL'

ORDER BY 
    c.candidate_id 
ASC;
```

```sql
WITH 

inter AS (
  SELECT DISTINCT
    user_id
  FROM 
    user_actions
  WHERE 
    EXTRACT(MONTH FROM event_date) = 6 AND
    EXTRACT(YEAR FROM event_date) = 2022 AND
    event_type IN ('sign-in', 'like', 'comment')
  
INTERSECT

  SELECT DISTINCT
    user_id
  FROM 
    user_actions
  WHERE 
    EXTRACT(MONTH FROM event_date) = 7 AND
    EXTRACT(YEAR FROM event_date) = 2022 AND
    event_type IN ('sign-in', 'like', 'comment')
)

SELECT 
  7 AS month,
  COUNT(*) AS active
FROM 
  inter
```

### **EXCEPT**

Subtração de conjuntos (consultas), ou seja, A - B remove tudo de B que esta em A

```sql
WITH 

sp_2025 AS (
  SELECT 
    riders_id
  FROM 
    signups
  WHERE 
    city = 'SP' AND
    EXTRACT(YEAR FROM signup_date) = 2025
),

rj_2025 AS (
  SELECT 
    riders_id
  FROM 
    signups
  WHERE 
    city = 'RJ' AND
    EXTRACT(YEAR FROM signup_date) = 2025
)

SELECT * FROM sp_2025  
EXCEPT 
SELECT * FROM rj_2025
```

```sql
SELECT DISTINCT
  driver_id
FROM 
  drivers

EXCEPT

SELECT DISTINCT
  driver_id
FROM 
  rides
```

### **DISTINCT e DISTINCT ON (a.col1, b.col2)**

Pode ser usado no SELECT DISTINCT para filtrar linhas completamente iguais (todas as colunas). Ou funções de agregação como COUNT(DISTINCT ...) para contar contar coisas unicas. O DISTINCT ON tira as duplicatas com base nas chaves dentro do ON() pegando sempre a primeira linha de cada (mantendo ordenações).

### **ROUND(valor, casas decimais)**

Arredonda casas decimais para quanto quiser
  
### **WINDOW FUNCTIONS**

Windows functions sempre seguem esse padrão

$$\text{Função}(X) \quad \mathbf{OVER} \quad \left( Y \right)$$

Em que: 
- X é uma função de agregação, ranking ou navegação
- Y é quem define quais linhas entram na agregação e qual ordem elas terão

#### **OVER()**

O OVER() funciona como uma janela de observação sobre a tabela inteira que permite calcular agregações, rankings e acúmulos sem destruir as linhas originais (diferente do GROUP BY, que as esmaga). Ele preserva a identidade de cada registro intacta e apenas adiciona uma nova coluna calculada ao lado, permitindo comparar o dado individual com o contexto do grupo de forma simples e direta.


```sql
WITH

freq_top10_by_song AS (
  SELECT 
    song_id,
    COUNT(*) AS freq
  FROM 
    global_song_rank
  WHERE 
    rank <= 10
  GROUP BY
    song_id
),


rank_artists AS (
  SELECT
    s.artist_id,
    DENSE_RANK() OVER(ORDER BY SUM(f.freq) DESC) AS rnk
  FROM 
    songs AS s JOIN freq_top10_by_song AS f ON s.song_id = f.song_id
  GROUP BY
    s.artist_id
)


SELECT 
  a.artist_name,
  ra.rnk
FROM 
  rank_artists AS ra JOIN artists AS a ON ra.artist_id = a.artist_id
WHERE 
  ra.rnk <= 5
ORDER BY 
  ra.rnk ASC
```


#### **PARTITION BY**

Separa a aplicação função em grupos diferentes da janela do OVER(). Sem o PARTITION BY o resultado leva em consideração todas as linhas. Com o PARTITION BY o resultado é criado por grupo. 

Se qualquer funcao de agregacao (SUM, AVG, MIN, MAX, COUNT...) for usada junto com PARTITION BY e apenas com ele. Entao o comportamento é identico ao do GROUP BY porém sem colapsar as linhas, apenas copiando o valor do grupo para todas as linhas do grupo. (Equivalente a um .transform do pandas)

```sql
SELECT 
  SUM(fare) OVER (PARTITION BY city) -- cada linha da cidade x vai ter a media da cidade x
FROM 
  rides
```

#### **ORDER BY**

Uma vez que a clausula ORDER BY é usada dentro do OVER() ele deixa de levar em consideracao o grupo inteiro de uma vez e vai passar de linha em linha (do rank 1 ao rank final) fazendo operacoes como DENSE_RANK() e LAG() em que a ordem importa. 

Por exemplo o comportamento padrao do SUM() junto com order é uma soma acumulada ate a linha atual.

```sql
WITH cumulative AS (
  SELECT 
    searches,
    SUM(num_users) OVER (ORDER BY searches ASC) AS cum_asc,
    SUM(num_users) OVER (ORDER BY searches DESC) AS cum_desc,
    SUM(num_users) OVER () AS total_n
  FROM 
    search_frequency
)
SELECT 
  ROUND(AVG(searches * 1.0), 1) AS median
FROM 
  cumulative
WHERE 
  cum_asc >= total_n / 2.0 
  AND cum_desc >= total_n / 2.0;
```

#### **ROWS/RANGE BETWEEN [início] AND [fim]**

ROWS BETWEEN [início] AND [fim] tal que as opcoes para inicio e fim:

```sql
N PRECEDING → N linhas antes da atual
CURRENT ROW → a própria linha atual
N FOLLOWING → N linhas depois da atual
UNBOUNDED PRECEDING → desde o início da partição
UNBOUNDED FOLLOWING → até o final da partição
```

ROWS conta literalmente linhas entao se temos linhas iguais no ranking apenas uma entra, RANGE olha para o rank da linha entao se tem duplicatas contas ambas

```sql
SELECT
  city, 
  ride_date, 
  ride_id, 
  fare_amount,
  SUM(fare_amount) OVER (
    PARTITION BY 
      city
    ORDER BY
      ride_date ASC
    ROWS BETWEEN 
      UNBOUNDED PRECEDING AND CURRENT ROW
  ) AS running_total,
  100 * fare_amount::DECIMAL / NULLIF(SUM(fare_amount) OVER (
    PARTITION BY city, ride_date
  ), 0) AS pct_of_day_total
FROM 
  rides
```

```sql
WITH 
  ranked_rides AS (
    SELECT
      rider_id,
      ride_date,
      fare_amount,
      LAG(ride_date, 1) OVER (
        PARTITION BY
          rider_id
        ORDER BY
          ride_date ASC
      ) AS last_ride_date,
      AVG(fare_amount) OVER (
        PARTITION BY
          rider_id
        ORDER BY
          ride_date ASC
        ROWS 
          BETWEEN 2 PRECEDING AND CURRENT ROW 
      ) AS 3_avg
    FROM 
      rides
  )

SELECT
  rider_id,
  ride_date,
  fare_amount,
  DATEDIFF('days', last_ride_date, ride_date) AS days_since_last_ride,
  3_avg
FROM
  ranked_rides
```

```sql 
SELECT 
  MAX(fare_amount) OVER(
    PARTITION BY 
      driver_id
    ORDER BY  
      ride_date ASC
    ROWS 
      BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) 
FROM 
  rides
```

```sql
SELECT 
  AVG(fare_amount) OVER(
    PARTITION BY 
      driver_id 
    ORDER BY 
      ride_date ASC
    ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
  ) AS type1_window,
  AVG(fare_amount) OVER(
    PARTITION BY 
      driver_id 
    ORDER BY 
      ride_date ASC
    ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING
  ) AS type2_window,
  AVG(fare_amount) OVER(
    PARTITION BY 
      driver_id 
    ORDER BY 
      ride_date ASC
    ROWS BETWEEN CURRENT ROW AND 2 FOLLOWING
  ) AS type3_window
FROM 
  rides
```

```sql
SELECT 
  SUM(fare_amount) OVER(
    PARTITION BY 
      driver_id 
    ORDER BY 
      ride_date ASC
    ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
  ) AS cumulative_sum,
  SUM(fare_amount) OVER(
    PARTITION BY 
      driver_id 
    ORDER BY 
      ride_date ASC
    ROWS BETWEEN CURRENT ROW AND UNBOUNDED FOLLOWING
  ) AS cumulative_sum_inverse
FROM
  rides
```

```sql
WITH 

daily AS (
  SELECT 
    driver_id,
    DATE_TRUNC('day', ride_date) AS day,
    SUM(fare_amount) AS daily_fare
  FROM
    rides   
  GROUP BY 
    driver_id,
    DATE_TRUNC('day', ride_date)
),

window3_avg AS (
  SELECT 
    driver_id,
    day,
    AVG(daily_fare) OVER (
      PARTITION BY 
        driver_id
      ORDER BY 
        day ASC
      ROWS 
        BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS avg3
  FROM 
    daily
),

count_month_rides AS (
  SELECT 
    driver_id,
    DATE_TRUNC('month', ride_date) AS month,
    COUNT(DISTINCT DATE_TRUNC('day', ride_date)) AS work_days
  FROM 
    rides
  GROUP BY 
    driver_id,
    DATE_TRUNC('month', ride_date)
)

SELECT 
  w.driver_id,
  w.day,
  w.avg3,
  c.month,
  c.work_days
FROM 
  window3_avg AS w JOIN count_month_rides AS c ON w.driver_id = c.driver_id AND DATE_TRUNC('month', w.day) = c.month
```


### **Funções de navegação**

```sql
SELECT 
  data_venda,
  valor AS venda_hoje,
  
  -- Pega a venda da 1ª linha ANTERIOR (Ontem)
  LAG(valor, 1) OVER (ORDER BY data_venda) AS venda_ontem,
  
  -- Pega a venda da 1ª linha SEGUINTE (Amanhã)
  LEAD(valor, 1) OVER (ORDER BY data_venda) AS venda_amanha
FROM 
  vendas_diarias;
```

#### **LAG(coluna, deslocamento k, valor padrão)**

O LAG() acessa o valor de uma única célula localizada exatamente $k$ linhas acima (atrás) da linha atual, considerando a ordem definida na janela do OVER(). Caso não exista retorna o valor padrão ou nulo por padrão. Olha para linhas que tem rank < que o rank da linha atual.

```sql
WITH daily_tweets AS (
    SELECT user_id, tweet_date, COUNT(tweet_id) AS tweet_count
    FROM tweets
    GROUP BY user_id, tweet_date
)
SELECT 
    user_id, 
    tweet_date, 
    ROUND(
        AVG(tweet_count) OVER (
            PARTITION BY user_id 
            ORDER BY tweet_date ASC 
            ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
        ), 2
    ) AS rolling_avg_3d 
FROM daily_tweets;
```
```sql
WITH daily_transactions AS (
    SELECT DISTINCT
        user_id,
        transaction_date::DATE AS transaction_date
    FROM transactions
),

with_lags AS (
    SELECT
        user_id,
        transaction_date,

        LAG(transaction_date, 1) OVER (
            PARTITION BY user_id
            ORDER BY transaction_date
        ) AS prev_day,

        LAG(transaction_date, 2) OVER (
            PARTITION BY user_id
            ORDER BY transaction_date
        ) AS two_days_ago

    FROM daily_transactions
)

SELECT DISTINCT
    user_id
FROM with_lags
WHERE
    prev_day = transaction_date - 1
    AND two_days_ago = transaction_date - 2;
```


#### **LEAD(coluna, deslocamento k, valor padrão)**

O LEAD() acessa o valor de uma única célula localizada exatamente $k$ linhas abaixo (frente) da linha atual, considerando a ordem definida na janela do OVER(). Caso não exista retorna o valor padrão ou nulo por padrão. Olha para linhas que tem rank > que o rank da linha atual.

```sql
WITH 

rides_w_number_and_next_ride AS (
  SELECT 
    u.user_id,
    r.ride_date AS ride_date,
    u.registration_date,
    LEAD(r.ride_date,1) OVER (PARTITION BY user_id ORDER BY ride_date) AS next_ride, --- vira null 
    ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY ride_date) AS row_n 
  FROM 
    rides AS r JOIN users AS u 
    ON r.user_id = u.user_id
)

SELECT 
  ROUND(AVG(DATE(next_ride) - DATE(ride_date)),2) AS average_delay
FROM
    rides_w_number_and_next_ride
WHERE 
  row_n = 1 AND
  DATE(ride_date) = DATE(registration_date)
```

### **Funções de ranking**

#### **ROW_NUMBER()**

Numeração sequencial única (1, 2, 3...) para cada linha. Desempata arbitrariamente se houver valores iguais, ou seja, se 2 linhas são iguais vão receber posições diferentes (3,4).

```sql
WITH transactions_w_number AS (
  SELECT 
    *,
    ROW_NUMBER() OVER(PARTITION BY user_id ORDER BY transaction_date) AS row_n
  FROM 
    transactions
)

SELECT 
  t.user_id,
  t.spend,
  t.transaction_date
FROM 
  transactions_w_number AS t 
WHERE
  row_n = 3
```

```sql
WITH 

numbered_measurements AS (
  SELECT 
    measurement_time::DATE AS day_,
    measurement_value AS value_,
    ROW_NUMBER() OVER (PARTITION BY measurement_time::DATE ORDER BY measurement_time::TIME) AS row_n
  FROM 
    measurements
)

SELECT 
  day_,
  SUM(
    CASE
      WHEN row_n % 2 = 0 THEN 0 
      ELSE value_
    END
  ) AS odd_sum,
  SUM(
    CASE
      WHEN row_n % 2 = 0 THEN value_
      ELSE 0
    END
  ) AS even_sum
FROM 
  numbered_measurements
GROUP BY
  day_
```

```sql
WITH product_totals AS (
    SELECT
        category,
        product,
        SUM(spend) AS total_spend
    FROM product_spend
    WHERE
        transaction_date >= '2022-01-01'
        AND transaction_date < '2023-01-01'
    GROUP BY
        category,
        product
),

ranked_products AS (
    SELECT
        category,
        product,
        total_spend,
        ROW_NUMBER() OVER (
            PARTITION BY category
            ORDER BY total_spend DESC
        ) AS row_n
    FROM product_totals
)

SELECT
    category,
    product,
    total_spend
FROM ranked_products
WHERE row_n <= 2;
```

```sql
WITH 

num_cards AS (
  SELECT 
    *,
    ROW_NUMBER() OVER(PARTITION BY card_name ORDER BY issue_year ASC, issue_month ASC) AS rank_
  FROM 
    monthly_cards_issued
)

SELECT 
  card_name,
  issued_amount
FROM
  num_cards
WHERE 
  rank_= 1
ORDER BY
  issued_amount DESC
```
  
#### **RANK()**

Atribui a mesma posição em caso de empate, mas pula as posições seguintes (ex: 1, 2, 2, 4).

#### **DENSE_RANK()**

Atribui a mesma posição em caso de empate e não pula posições (ex: 1, 2, 2, 3).

```sql
WITH 
  
ranked_products AS (
  SELECT
    DENSE_RANK() OVER (PARTITION BY p.category_name ORDER BY ps.sales_quantity DESC, ps.rating DESC) AS rnk,
    *
  FROM 
    products AS p JOIN product_sales AS ps ON p.product_id = ps.product_id
)

SELECT 
  category_name,
  product_name
FROM 
  ranked_products
WHERE 
  rnk = 1

```

```sql
WITH 

moda AS (
  SELECT 
    *,
    DENSE_RANK() OVER (ORDER BY order_occurrences DESC) AS rank
  FROM 
    items_per_order
)

SELECT 
  item_count
FROM 
  moda
WHERE 
  rank = 1
ORDER BY 
  item_count ASC
```

```sql
WITH 

num_transactions AS  (

  SELECT
    *,
    DENSE_RANK() OVER(PARTITION BY user_id ORDER BY transaction_date DESC) AS rank_
  FROM 
    user_transactions
)

SELECT
  transaction_date,
  user_id, 
  COUNT(*)
FROM 
  num_transactions
WHERE 
  rank_ = 1
GROUP BY
  transaction_date,
  user_id
ORDER BY
  transaction_date ASC
```

```sql
WITH 

temp_ AS (

  SELECT
    d.department_name,
    e.name, 
    e.salary,
    DENSE_RANK() OVER(PARTITION BY d.department_id ORDER BY e.salary DESC) AS row_n
  FROM
    employee AS e JOIN department AS d 
    ON e.department_id = d.department_id
)

SELECT 
  department_name,
  name, 
  salary
FROM 
  temp_
WHERE
  row_n IN (1,2,3)
ORDER BY 
  department_name ASC, salary DESC, name ASC
```

```sql
WITH 

employee_w_row_n AS (
  SELECT
    DENSE_RANK() OVER(ORDER BY e.salary DESC) AS row_n,
    e.salary
  FROM 
    employee AS e
)

SELECT DISTINCT 
  salary
FROM 
  employee_w_row_n 
WHERE
  row_n = 2
```

### **Funções de agregação**

#### **COUNT()**

Conta o total de registros dentro do intervalo da janela.

```sql
SELECT 
  ROUND(
    COUNT(DISTINCT CASE WHEN t.signup_action = 'Confirmed' THEN e.email_id END)::DECIMAL
    / 
    COUNT(DISTINCT e.email_id)
  , 2) AS confirm_rate
FROM 
    emails AS e
  LEFT JOIN 
    texts AS t 
  ON 
    e.email_id = t.email_id;
```
```sql
SELECT 
  ROUND( 100.0*
    COUNT(
      CASE 
        WHEN call_category = 'n/a' THEN case_id 
        WHEN call_category IS NULL THEN case_id
        ELSE NULL
      END
    )
    /
    COUNT(*)
  ,1)
FROM 
  callers
```

#### **SUM()**

Soma os valores da janela

```sql
SELECT 
  ROUND(
    SUM(item_count * order_occurrences)::DECIMAL /
    SUM(order_occurrences)
  ,1)
FROM 
  items_per_order
```
```sql
SELECT 
  manufacturer,
  COUNT(*),
  - SUM(total_sales - cogs) AS loss
FROM 
  pharmacy_sales
WHERE 
  (total_sales - cogs < 0)
GROUP BY 
  manufacturer 
ORDER BY
  loss DESC
```
#### **AVG()**

Calcula a média do grupo. Ignora nulos.

```sql
WITH 

ranked_fare AS (
  SELECT 
    driver_id,
    fare_amount,
    DENSE_RANK() OVER(
      PARTITION BY driver_id
      ORDER BY fare_amount DESC, ride_date DESC
    ) AS fare_rank,
    AVG(fare_amount) OVER(
      PARTITION BY driver_id
    ) AS driver_avg
  FROM
    rides
)

SELECT 
  driver_id,
  fare_amount AS second_highest,
  driver_avg 
FROM 
  ranked_fare
WHERE 
  fare_rank = 2 AND fare_amount > driver_avg  
```

### **PERCENTILE_CONT(percentile) WITHIN GROUP(ORDER BY column)**

Calcula o percentil de uma coluna ordenada da forma definida no GROUP

```sql

WITH pu_ AS (
    SELECT 
        pu_location,
        SUM(total_amount) AS revenue
    FROM trips
    GROUP BY pu_location
),

median_ AS (
    SELECT
        PERCENTILE_CONT(0.5) WITHIN GROUP (
            ORDER BY revenue
        ) AS median_revenue
    FROM pu_
),

filtered AS (
    SELECT
        p.pu_location,
        p.revenue
    FROM pu_ AS p
    CROSS JOIN median_ AS m
    WHERE
        p.revenue > 1.5 * m.median_revenue
)

SELECT 
    pu_location,
    revenue
FROM filtered
ORDER BY revenue DESC
LIMIT 10;
```

#### **MIN() e MAX()**

Retorna o min ou max do grupo

```sql
SELECT 
  card_name,
  MAX(issued_amount) - MIN(issued_amount) as difference
FROM 
  monthly_cards_issued
GROUP BY 
  card_name
ORDER BY 
  difference DESC
```

### **LIMIT**

Limita o numero de linhas retornadas de baixa para cima

```sql
SELECT 
  m.sender_id,
  COUNT(m.message_id) AS message_count
FROM 
  messages AS m 
WHERE 
  m.sent_date >= '2022/08/01' AND  m.sent_date < '2022/09/01'
GROUP BY 
  m.sender_id
ORDER BY 
  message_count DESC
LIMIT 
  2
```

### **COALESCE(Valor, Valor-caso-nulo)**

Caso um valor venha nulo substitui por outro padrão

### **MOD()**

Função de modulo que é mais segura que %

### **NULLIF(coluna, valor)**

transforma em nulo se a coluna tiver o valor especificado

```sql
WITH 
month_fare AS (
  SELECT 
    city,
    SUM(
      CASE 
        WHEN DATE_TRUNC('month', ride_date) = '2026-08-01' THEN fare_amount
        ELSE 0
      END
    ) AS aug,
    SUM(
      CASE 
        WHEN DATE_TRUNC('month', ride_date) = '2026-07-01' THEN fare_amount
        ELSE 0
      END
    ) AS july
  FROM  
    rides
  GROUP BY 
    city
)

SELECT
  city,
  july,
  aug,
  ((aug - july) / NULLIF(july, 0))* 100
FROM 
  month_fare

```

### **TRUNC(valor, x)**

Corta na xth casa decimal, o padrão é x = 0 que trunca para inteiro 

### **FLOOR()**

Arredonda para baixo

## **ORDER BY**

```sql
SELECT 
  drug,
  (total_sales - cogs) AS proft
FROM 
  pharmacy_sales
ORDER BY  
  proft DESC
LIMIT 
  3
```

Ordena o resultado do SELECT em ascendente ASC ou descendente DESC. Pode ser usado também com window functions para ordenar a janela do OVER()

## **DATE FUNCTIONS**

### **MIN/MAX/DESC/ASC em datas**

MIN -> data mais antiga / menor data
MAX -> data mais nova / maior data
DESC -> do mais recente para o mais antigo 
ASC -> do mais antigo ao mais recente

### **AT TIME ZONE** 

Converte um timestampz (timestamp com timezone) para outro timestampz com timezone definida. Entretanto se a entrada for um timestamp sem timezone (sem o z), usar essa funcao apenas rotula o timestamp bruto como timestampz na timezone escolhida. O uso é *[timestampz] AT TIME ZONE 'nome da timezone nova'*

```sql 
WITH 

deduplicated_trips AS (
  SELECT DISTINCT
    *
  FROM 
    trips AS t INNER JOIN cities AS c ON t.city_id = c.city_id
  WHERE 
    status = 'completed' AND 
    city_name = 'San Francisco' AND 
    DATE_TRUNC('year' ,trip_timestamp_utc AT TIME ZONE 'UTC' AT TIME ZONE timezone) = '2024-01-01'
)

SELECT 
  TO_CHAR(trip_timestamp_utc AT TIME ZONE 'UTC' AT TIME ZONE timezone, 'Mon'),
  COUNT(trip_id)
FROM 
  deduplicated_trips
GROUP BY
  TO_CHAR(trip_timestamp_utc AT TIME ZONE 'UTC' AT TIME ZONE timezone, 'Mon')
```

```sql
WITH 

deduplicated_trips AS (
  SELECT DISTINCT
    *
  FROM 
    trips
  WHERE 
    fare_amount IS NOT NULL AND 
    status = 'completed' AND 
    DATE_TRUNC('year', trip_timestamp_utc AT TIME ZONE 'UTC' AT TIME ZONE 'America/Sao_Paulo') = '2026-01-01'
),

fare_by_driver AS (
  SELECT 
    driver_id,
    SUM(fare_amount) AS total_earned
  FROM 
    deduplicated_trips
  GROUP BY 
    driver_id
  ORDER BY 
    total_earned DESC
)

SELECT 
  *
FROM 
  fare_by_driver
LIMIT 1

```


### **DATE_TRUNC(Unidade, data)**

Trunca a data mantendo apenas informacoes maiores que a unidade, por exemplo:

```sql
DATE_TRUNC('year', '2026-08-27 14:35:22')   → 2026-01-01 00:00:00
DATE_TRUNC('month', '2026-08-27 14:35:22')  → 2026-08-01 00:00:00
DATE_TRUNC('day', '2026-08-27 14:35:22')    → 2026-08-27 00:00:00
DATE_TRUNC('hour', '2026-08-27 14:35:22')   → 2026-08-27 14:00:00
```

```sql
SELECT 
  rider_id,
  created_at,
  TO_CHAR(created_at, 'Mon-YYYY') AS month,
  ticket_id,
  subject,
  DATEDIFF(
    'days',
    LAG(created_at, 1) OVER(
      PARTITION BY 
        rider_id, 
        DATE_TRUNC('month', created_at)
      ORDER BY 
        created_at ASC 
    ), 
  created_at
  ) AS days_since_previous_ticket_on_same_month,

FROM 
  support_tickets 
WHERE 
  LOWER(subject) LIKE '%refund%'
ORDER BY 
  rider_id ASC,
  created_at ASC 
```

```sql
WITH 

total_fare AS (
  SELECT 
    city,
    driver_id,
    SUM(fare_amount) AS total_amount
  FROM 
    rides 
  WHERE 
    DATE_TRUNC('month', ride_date) = '2026-08-01'
  GROUP BY 
    city,
    driver_id
),

ranked_drivers AS (
  SELECT 
    city,
    driver_id,
    DENSE_RANK() OVER(
      PARTITION BY 
        city 
      ORDER BY
        total_amount DESC 
    ) AS rnk
  FROM
    total_fare 
)

SELECT 
  city, 
  driver_id
FROM 
  ranked_drivers 
WHERE 
  rnk = 1

```

### **DATEDIFF(Unidade, start_date, end_date)**

Retorna a diferenca entre 2 datas ou timestamps em uma unidade como days, hours, minutes e etc. end_date > start_date pois é computado como end_date - start_date

```sql
SELECT 
  DATE_TRUNC('month', pickup_time) AS month,
  AVG(DATEDIFF('minutes', pickup_time, dropoff_time)) AS avg_trip_duration,
  COUNT(driver_id) AS num_trips
FROM 
  trips
GROUP BY 
  DATE_TRUNC('month', pickup_time)
HAVING 
  AVG(DATEDIFF('minutes', pickup_time, dropoff_time)) > 15
ORDER BY 
  month ASC;
```

```sql 
WITH 

last_rides AS (
SELECT
  rider_id,
  ride_date,
  ROW_NUMBER() OVER(
    PARTITION BY 
      rider_id
    ORDER BY
      ride_date ASC 
  ) AS rnk,
  LAG(ride_date,1) OVER(
    PARTITION BY 
      rider_id
    ORDER BY
      ride_date ASC 
  ) AS last_ride_date
FROM
  rides
)

SELECT 
  rider_id,
  ride_date AS second_date,
  last_ride_date AS first_date,
  DATEDIFF('day', last_ride_date, ride_date) AS day_since_first_ride
FROM 
  last_rides
WHERE 
  rnk = 2
```


### **EXTRACT(MONTH/DAY/YEAR/HOUR/SECOND/MINUTE FROM data)**

Serve para extrair dados de data ou hora de date/timestamps. Sintaxe de PostgreSQL.

```sql
SELECT
  EXTRACT(MONTH FROM r.submit_date) AS mth,
  r.product_id AS product,
  ROUND(AVG(r.stars),2) AS avg_stars
FROM 
  reviews AS r
GROUP BY
  EXTRACT(MONTH FROM r.submit_date),
  r.product_id
ORDER BY
  mth, product
```

### **(Timestamp a ser convertido)::DATE**

Função que converte TIMESTAMP (Data + Horas) para DATE (apenas data). Qualquer operação com DATE retorna já em dias. Operações com TIMESTAMP retornam itens do tipo INTERVAL com dias, horas, minutos e segundos.

```sql
SELECT DISTINCT
  user_id
FROM 
  emails AS e JOIN texts AS t ON e.email_id = t.email_id
WHERE 
  t.action_date::DATE = e.signup_date::DATE + 1 AND 
  t.signup_action = 'Confirmed'
```
```sql
SELECT 
  p.user_id,
  MAX(p.post_date::DATE) - MIN(p.post_date::DATE) AS days_between
FROM 
  posts AS p 
WHERE 
  p.post_date >= '2021/01/01' AND p.post_date < '2022/01/01'
GROUP BY 
  p.user_id
HAVING 
  COUNT(p.post_id) >= 2
```

### **(Timestamp a ser convertido)::TIME**

Converte timestamp para TIME que preserva apenas horas (hh-mm-ss)

### **TO_CHAR(timestamp, 'formato')**

Converte um timestamp para um formato especifico em string como MM-YYYY (06-2022) ou Mon-YYYY (Jun-2022)

```sql
SELECT 
    TO_CHAR(trans_date,'YYYY-MM') AS month,
    country,
    COUNT(*) AS trans_count,
    COUNT(
        CASE
            WHEN state = 'approved' THEN state
            ELSE NULL
        END
    ) AS approved_count,
    SUM(amount) AS trans_total_amount,
    SUM(
        CASE 
            WHEN state = 'approved' THEN amount
            ELSE 0
        END
    ) AS approved_total_amount
FROM 
    Transactions 
GROUP BY
    TO_CHAR(trans_date,'YYYY-MM'), 
    country
```

## **STRING MANIPULATION**

### **LIKE**

Comparacao de strings: % é qualquer coisa de qualquer tamanho. 

```sql
LIKE '%gmail.com'      -- termina com "gmail.com"
LIKE 'A%'               -- começa com "A"
LIKE '%uber%'           -- contém "uber" em qualquer posição
LIKE '_a%'              -- segunda letra é "a" (_ = exatamente 1 caractere qualquer)
```

```sql
SELECT 
  d.driver_id,
  COUNT(t.trip_id) AS trip_num,
  AVG(t.fare) AS fare_avg
FROM 
  trips AS t 
JOIN 
  drivers AS d ON t.driver_id = d.driver_id
WHERE 
  d.email LIKE '%gmail.com'
  AND DATEDIFF('month', d.signup_date, '2026-08-30') <= 6
  AND (
    d.driver_name LIKE 'A%' OR 
    d.driver_name LIKE 'E%' OR 
    d.driver_name LIKE 'I%' OR
    d.driver_name LIKE 'O%' OR 
    d.driver_name LIKE 'U%'
  )
GROUP BY
  d.driver_id
ORDER BY 
  trip_num DESC;
```

```sql
WITH 

refund_tickets AS (
    SELECT
        t.ticket_id,
        t.rider_id,
        t.created_at,
        LAG(t.created_at) OVER (
            PARTITION BY t.rider_id
            ORDER BY t.created_at, t.ticket_id
        ) AS previous_created_at
    FROM support_tickets AS t
    WHERE
        LOWER(t.subject) LIKE '%refund%'
        AND t.created_at >= '2026-01-01'
        AND t.created_at < '2027-01-01'
),

rider_stats AS (
    SELECT
        rider_id,
        COUNT(*) AS refund_ticket_count,
        COUNT(DISTINCT DATE_TRUNC('day', created_at)) AS distinct_contact_days,
        AVG(
            DATEDIFF(
                'day',
                previous_created_at,
                created_at
            )
        ) AS avg_days_between_tickets
    FROM refund_tickets
    GROUP BY rider_id
    HAVING
        COUNT(*) >= 3 AND 
        COUNT(DISTINCT DATE_TRUNC('day', created_at)) >= 2
),

ranked_riders AS (
    SELECT
        r.city,
        r.rider_id,
        CONCAT(r.first_name, ' ', r.last_name) AS rider_name,
        rs.refund_ticket_count,
        rs.distinct_contact_days,
        rs.avg_days_between_tickets,

        ROW_NUMBER() OVER (
            PARTITION BY r.city
            ORDER BY
                rs.refund_ticket_count DESC,
                rs.distinct_contact_days DESC,
                r.rider_id ASC
        ) AS city_rank

    FROM rider_stats AS rs
    INNER JOIN riders AS r
        ON rs.rider_id = r.rider_id
)

SELECT
    city,
    rider_name,
    refund_ticket_count,
    distinct_contact_days,
    avg_days_between_tickets,
    city_rank
FROM ranked_riders
WHERE city_rank <= 3
ORDER BY
    city ASC,
    city_rank ASC;
```

### **LOWER / UPPER**

Converte string para totalmente minuscula ou maiuscula 

### **CONCAT**

Usando para concatenar varias coisas em string por exemplo: CONCAT('Soma é ', SUM(), ' mil dolares')

```sql 
SELECT 
  manufacturer,
  CONCAT('$',
    ROUND(
      SUM(total_sales) / 1000000
    ),
    ' million'
  ) AS sale
FROM 
  pharmacy_sales
GROUP BY
  manufacturer
ORDER BY 
  (SUM(total_sales) / 1000000) DESC,
  manufacturer ASC
```

```sql
WITH 

users_w_trips AS (
  SELECT
    user_id,
    COUNT(trip_id) AS n_trips,
    SUM(fare) AS total_spend
  FROM 
    trips
  WHERE 
    status = 'completed'
  GROUP BY 
    user_id
)

SELECT 
  CONCAT(u.first_name, ' ', u.last_name) AS full_name,
  COALESCE(n_trips, 0) AS trips_number,
  COALESCE(total_spend, 0) AS total_amount,
  (
    CASE
      WHEN COALESCE(n_trips, 0) >= 2 THEN 'Active'
      WHEN COALESCE(n_trips, 0) = 1 THEN 'Occasional'
      ELSE 'Inactive'
    END
  )
FROM
  users AS u LEFT JOIN users_w_trips AS uwt ON u.user_id = uwt.user_id

```

