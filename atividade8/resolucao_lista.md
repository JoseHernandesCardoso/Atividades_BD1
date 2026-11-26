# Resolução Atividade 8 -- 2° bimestre

## 1
```pgsql
select count(*)
  from produto;
```

| count |
| ----- |
| 8     |

## 2
```pgsql
select count(*)
  from categoria;
```

| count |
| ----- |
| 6     |

## 3
```pgsql
select sum(estoque)
  from produto;
```

| sum |
| --- |
| 141 |

## 4
```pgsql
select sum(estoque*preco) as total
  from produto;
```

| total    |
| -------- |
| 86577.50 |

## 5
```pgsql
select avg(preco) as preco_medio
  from produto;
```

| preco_medio          |
| -------------------- |
| 871.5000000000000000 |

## 6
```pgsql
select 
  min(preco) as preco_min,
  max(preco) as preco_max
  from produto;
```

| preco_min | preco_max |
| --------- | --------- |
| 25.00     | 3850.00   |

## 7
```pgsql
select 
  p.nome as produto,
  p.preco,
  c.nome as categoria
  from produto as p
    inner join categoria as c
    on c.id_categoria = p.id_categoria
  where p.preco = (select min(preco) from produto);
```

| produto | preco | categoria  |
| ------- | ----- | ---------- |
| Caderno | 25.00 | Escritório |

## 8
```pgsql
select
  c.nome as categoria,
  count(p.id_categoria) as quantidade_produtos
  from categoria as c
    left join produto as p
    on p.id_categoria = c.id_categoria
  group by c.nome
  order by c.nome asc;
```

| categoria   | quantidade_produtos |
| ----------- | ------------------- |
| Acessórios  | 1                   |
| Eletrônicos | 1                   |
| Escritório  | 2                   |
| Games       | 1                   |
| Informática | 3                   |
| Maquiagem   | 0                   |

## 9
```pgsql
select
  c.nome as categoria,
  sum(p.estoque) as quantidade_estoque
  from categoria as c
    left join produto as p
    on p.id_categoria = c.id_categoria
  group by c.nome
  order by c.nome asc;
```

| categoria   | quantidade_estoque |
| ----------- | ------------------ |
| Acessórios  | 12                 |
| Eletrônicos | 12                 |
| Escritório  | 59                 |
| Games       | 10                 |
| Informática | 48                 |
| Maquiagem   | null               |

## 10
```pgsql
select 
  c.nome as categoria,
  avg(p.preco) as preco_medio,
  min(p.preco) as preco_min,
  max(p.preco) as preco_max
  from categoria as c
    left join produto as p
    on p.id_categoria = c.id_categoria
  group by c.nome;
```

| categoria   | preco_medio           | preco_min | preco_max |
| ----------- | --------------------- | --------- | --------- |
| Eletrônicos | 1350.0000000000000000 | 1350.00   | 1350.00   |
| Informática | 1382.3333333333333333 | 104.50    | 3850.00   |
| Acessórios  | 250.0000000000000000  | 250.00    | 250.00    |
| Escritório  | 462.5000000000000000  | 25.00     | 900.00    |
| Games       | 300.0000000000000000  | 300.00    | 300.00    |
| Maquiagem   | null                  | null      | null      |

## 11
```pgsql
select
  c.nome as categoria,
  sum(p.estoque * p.preco) as valor_estoque
  from categoria as c
    left join produto as p
    on p.id_categoria = c.id_categoria
  group by c.nome;
```

| categoria   | valor_estoque |
| ----------- | ------------- |
| Eletrônicos | 16200.00      |
| Informática | 55027.50      |
| Acessórios  | 3000.00       |
| Escritório  | 9350.00       |
| Games       | 3000.00       |
| Maquiagem   | null          |

## 12
```pgsql
select
  c.nome as categoria,
  string_agg(p.nome, ', ' order by p.nome) as produtos
  from categoria as c
    left join produto as p
    on p.id_categoria = c.id_categoria
  group by c.nome
  order by c.nome asc;
```

| categoria   | produtos                 |
| ----------- | ------------------------ |
| Acessórios  | Headset                  |
| Eletrônicos | Monitor                  |
| Escritório  | Caderno, Impressora      |
| Games       | Controle sem fio         |
| Informática | Mouse, Notebook, Teclado |
| Maquiagem   | null                     |

## 13
```pgsql
select
  c.nome as categoria,
  count(p.id_categoria) filter (where p.preco > 100) as produtos_acima_100
  from categoria as c
    left join produto as p
    on p.id_categoria = c.id_categoria
  group by c.nome;
```

| categoria   | produtos_acima_100 |
| ----------- | ------------------ |
| Eletrônicos | 1                  |
| Informática | 3                  |
| Acessórios  | 1                  |
| Escritório  | 1                  |
| Games       | 1                  |
| Maquiagem   | 0                  |

## 14
```pgsql

```