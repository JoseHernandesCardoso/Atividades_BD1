# Resolução Atividade 7 -- 2° bimestre

 * Tabela Categoria:
    | id_categoria | nome        |
    | ------------ | ----------- |
    | 1            | Informática |
    | 2            | Escritório  |
    | 3            | Eletrônicos |
    | 4            | Acessórios  |
    | 5            | Games       |

 * Tabela Produtos:
    | id_produto | nome             | preco   | estoque | id_categoria |
    | ---------- | ---------------- | ------- | ------- | ------------ |
    | 1          | Notebook         | 3850.00 | 13      | 1            |
    | 2          | Mouse            | 104.50  | 20      | 1            |
    | 3          | Teclado          | 192.50  | 15      | 1            |
    | 4          | Monitor          | 1350.00 | 12      | 3            |
    | 5          | Impressora       | 900.00  | 9       | 2            |
    | 6          | Caderno          | 25.00   | 50      | 2            |
    | 7          | Headset          | 250.00  | 12      | 4            |
    | 8          | Controle sem fio | 300.00  | 10      | 5            |

## Exercício 1
```pgsql
select 
  produto.nome as produto,
  categoria.nome as categoria
  from produto
    inner join categoria
      on produto.id_categoria = categoria.id_categoria;
```

| produto          | categoria   |
| ---------------- | ----------- |
| Caderno          | Escritório  |
| Headset          | Acessórios  |
| Controle sem fio | Games       |
| Monitor          | Eletrônicos |
| Mouse            | Informática |
| Teclado          | Informática |
| Impressora       | Escritório  |
| Notebook         | Informática |

## Exercício 2
```pgsql
select 
  produto.nome as produto,
  produto.preco as preco,
  categoria.nome as categoria
  from produto
    inner join categoria
      on produto.id_categoria = categoria.id_categoria
  order by preco desc;
```

| produto          | preco   | categoria   |
| ---------------- | ------- | ----------- |
| Notebook         | 3850.00 | Informática |
| Monitor          | 1350.00 | Eletrônicos |
| Impressora       | 900.00  | Escritório  |
| Controle sem fio | 300.00  | Games       |
| Headset          | 250.00  | Acessórios  |
| Teclado          | 192.50  | Informática |
| Mouse            | 104.50  | Informática |
| Caderno          | 25.00   | Escritório  |

## Exercício 3
```pgsql
select 
  produto.nome as produto,
  produto.preco as preco,
  produto.estoque as estoque,
  categoria.nome as categoria
  from produto
    inner join categoria
      on produto.id_categoria = categoria.id_categoria
  where categoria.nome = 'Informática';
```

| produto  | preco   | estoque | categoria   |
| -------- | ------- | ------- | ----------- |
| Mouse    | 104.50  | 20      | Informática |
| Teclado  | 192.50  | 15      | Informática |
| Notebook | 3850.00 | 13      | Informática |

## Exercício 4
```pgsql
select 
  produto.nome as produto,
  produto.preco as preco,
  categoria.nome as categoria
  from produto
    inner join categoria
      on produto.id_categoria = categoria.id_categoria
  where produto.preco > 500
  order by preco asc;
```

| produto    | preco   | categoria   |
| ---------- | ------- | ----------- |
| Impressora | 900.00  | Escritório  |
| Monitor    | 1350.00 | Eletrônicos |
| Notebook   | 3850.00 | Informática |

## Exercício 5
```pgsql
select 
  p.nome as produto,
  p.preco as preco,
  c.nome as categoria
  from produto as p
    inner join categoria as c
      on p.id_categoria = c.id_categoria
  where c.nome = 'Informática' or c.nome = 'Escritório'
  order by p.nome asc;
```

| produto    | preco   | categoria   |
| ---------- | ------- | ----------- |
| Caderno    | 25.00   | Escritório  |
| Impressora | 900.00  | Escritório  |
| Mouse      | 104.50  | Informática |
| Notebook   | 3850.00 | Informática |
| Teclado    | 192.50  | Informática |

## Exercício 6
```pgsql
insert into categoria (nome)
  values ('Maquiagem');

select 
  c.nome as categoria,
  p.nome as produto
  from categoria as c
    left join produto as p
      on p.id_categoria = c.id_categoria;
```

| categoria   | produto          |
| ----------- | ---------------- |
| Escritório  | Caderno          |
| Acessórios  | Headset          |
| Games       | Controle sem fio |
| Eletrônicos | Monitor          |
| Informática | Mouse            |
| Informática | Teclado          |
| Escritório  | Impressora       |
| Informática | Notebook         |
| Maquiagem   | null             |

## Exercício 7

```pgsql
select 
  c.nome as categoria
  from categoria as c
    left join produto as p
      on p.id_categoria = c.id_categoria
  where p.id_produto is null;
```

| categoria |
| --------- |
| Maquiagem |

## Exercício 8

```pgsql
select 
  c.nome as categoria,
  p.nome as produto,
  p.preco as preco
  from categoria as c
    left join produto as p
      on p.id_categoria = c.id_categoria
      and p.preco > 100;
```

| categoria   | produto          | preco   |
| ----------- | ---------------- | ------- |
| Informática | Notebook         | 3850.00 |
| Informática | Teclado          | 192.50  |
| Informática | Mouse            | 104.50  |
| Escritório  | Impressora       | 900.00  |
| Eletrônicos | Monitor          | 1350.00 |
| Acessórios  | Headset          | 250.00  |
| Games       | Controle sem fio | 300.00  |
| Maquiagem   | null             | null    |

## Exercício 9
```pgsql
select 
  p.nome as produto,
  p.preco as preco,
  c.nome as categoria
  from categoria as c
    inner join produto as p
      on p.id_categoria = c.id_categoria;
```

| produto          | preco   | categoria   |
| ---------------- | ------- | ----------- |
| Caderno          | 25.00   | Escritório  |
| Headset          | 250.00  | Acessórios  |
| Controle sem fio | 300.00  | Games       |
| Monitor          | 1350.00 | Eletrônicos |
| Mouse            | 104.50  | Informática |
| Teclado          | 192.50  | Informática |
| Impressora       | 900.00  | Escritório  |
| Notebook         | 3850.00 | Informática |

```pgsql
select 
  p.nome as produto,
  p.preco as preco,
  c.nome as categoria
  from categoria as c
    left join produto as p
      on p.id_categoria = c.id_categoria;
```

| produto          | preco   | categoria   |
| ---------------- | ------- | ----------- |
| Caderno          | 25.00   | Escritório  |
| Headset          | 250.00  | Acessórios  |
| Controle sem fio | 300.00  | Games       |
| Monitor          | 1350.00 | Eletrônicos |
| Mouse            | 104.50  | Informática |
| Teclado          | 192.50  | Informática |
| Impressora       | 900.00  | Escritório  |
| Notebook         | 3850.00 | Informática |
| null             | null    | Maquiagem   |

 - Ao usar o inner join, apenas as categorias que possuem um produto são 
 exibidas, porém com um left join, até mesmo uma categoria sem nenhum produto 
 registrado aparece.

 ## Exercício 10
 - Fazendo a consulta do exercício 6 com `right join`:
 ```pgsql
select 
  c.nome as categoria,
  p.nome as produto
  from produto as p
    right join categoria as c
      on p.id_categoria = c.id_categoria;
 ```

| categoria   | produto          |
| ----------- | ---------------- |
| Escritório  | Caderno          |
| Acessórios  | Headset          |
| Games       | Controle sem fio |
| Eletrônicos | Monitor          |
| Informática | Mouse            |
| Informática | Teclado          |
| Escritório  | Impressora       |
| Informática | Notebook         |
| Maquiagem   | null             |

## Exercício 11
```pgsql
select 
  c.nome as categoria,
  p.nome as produto
  from produto as p
    cross join categoria as c;
```

| categoria   | produto          |
| ----------- | ---------------- |
| Informática | Caderno          |
| Informática | Headset          |
| Informática | Controle sem fio |
| Informática | Monitor          |
| Informática | Mouse            |
| Informática | Teclado          |
| Informática | Impressora       |
| Informática | Notebook         |
| Escritório  | Caderno          |
| Escritório  | Headset          |
| Escritório  | Controle sem fio |
| Escritório  | Monitor          |
| Escritório  | Mouse            |
| Escritório  | Teclado          |
| Escritório  | Impressora       |
| Escritório  | Notebook         |
| Eletrônicos | Caderno          |
| Eletrônicos | Headset          |
| Eletrônicos | Controle sem fio |
| Eletrônicos | Monitor          |
| Eletrônicos | Mouse            |
| Eletrônicos | Teclado          |
| Eletrônicos | Impressora       |
| Eletrônicos | Notebook         |
| Acessórios  | Caderno          |
| Acessórios  | Headset          |
| Acessórios  | Controle sem fio |
| Acessórios  | Monitor          |
| Acessórios  | Mouse            |
| Acessórios  | Teclado          |
| Acessórios  | Impressora       |
| Acessórios  | Notebook         |
| Games       | Caderno          |
| Games       | Headset          |
| Games       | Controle sem fio |
| Games       | Monitor          |
| Games       | Mouse            |
| Games       | Teclado          |
| Games       | Impressora       |
| Games       | Notebook         |
| Maquiagem   | Caderno          |
| Maquiagem   | Headset          |
| Maquiagem   | Controle sem fio |
| Maquiagem   | Monitor          |
| Maquiagem   | Mouse            |
| Maquiagem   | Teclado          |
| Maquiagem   | Impressora       |
| Maquiagem   | Notebook         |

## Exercício 12
```pgsql
CREATE TABLE cliente (
  id_cliente SERIAL PRIMARY KEY,
  nome VARCHAR(100) NOT NULL
);

CREATE TABLE pedido (
  id_pedido SERIAL PRIMARY KEY,
  data_pedido DATE NOT NULL,
  valor NUMERIC(10, 2) NOT NULL,
  id_cliente INTEGER NOT NULL,

  CONSTRAINT fk_pedido_cliente
    FOREIGN KEY (id_cliente)
    REFERENCES cliente (id_cliente)
);

INSERT INTO cliente (nome) VALUES
  ('Ana'),
  ('Bruno'),
  ('Carla');

INSERT INTO pedido (data_pedido, valor, id_cliente) VALUES
  ('2026-01-10', 150.00, 1),
  ('2026-02-15', 320.50, 2),
  ('2026-03-05', 75.90, 1),
  ('2026-04-20', 499.99, 2);
```

### a)
```pgsql
select 
  p.id_pedido, 
  p.valor,
  c.nome as cliente,
  p.data_pedido as data
  from pedido as p
    inner join cliente as c
      on c.id_cliente = p.id_cliente;
```

| id_pedido | valor  | cliente | data       |
| --------- | ------ | ------- | ---------- |
| 1         | 150.00 | Ana     | 2026-01-10 |
| 2         | 320.50 | Bruno   | 2026-02-15 |
| 3         | 75.90  | Ana     | 2026-03-05 |
| 4         | 499.99 | Bruno   | 2026-04-20 |

### b)
```pgsql
select 
  c.nome as cliente,
  p.id_pedido, 
  p.valor,
  p.data_pedido as data
  from cliente as c
    left join pedido as p
      on c.id_cliente = p.id_cliente
  order by cliente asc;
```

| cliente | id_pedido | valor  | data       |
| ------- | --------- | ------ | ---------- |
| Ana     | 1         | 150.00 | 2026-01-10 |
| Ana     | 3         | 75.90  | 2026-03-05 |
| Bruno   | 2         | 320.50 | 2026-02-15 |
| Bruno   | 4         | 499.99 | 2026-04-20 |
| Carla   | null      | null   | null       |

### c)
```pgsql
select 
  c.nome as cliente,
  p.id_pedido
  from cliente as c
    left join pedido as p
      on c.id_cliente = p.id_cliente
  where p.id_cliente is null;
```

| cliente | id_pedido |
| ------- | --------- |
| Carla   | null      |

### d)
```pgsql
select 
  c.nome as cliente,
  p.id_pedido, 
  p.valor,
  p.data_pedido as data
  from cliente as c
    left join pedido as p
      on c.id_cliente = p.id_cliente
  order by data asc;
```

| cliente | id_pedido | valor  | data       |
| ------- | --------- | ------ | ---------- |
| Ana     | 1         | 150.00 | 2026-01-10 |
| Bruno   | 2         | 320.50 | 2026-02-15 |
| Ana     | 3         | 75.90  | 2026-03-05 |
| Bruno   | 4         | 499.99 | 2026-04-20 |
| Carla   | null      | null   | null       |

### e)
```pgsql
select 
  c.nome as cliente,
  p.id_pedido, 
  p.valor,
  p.data_pedido as data
  from pedido as p
    inner join cliente as c
      on p.id_cliente = c.id_cliente
  where c.nome = 'Bruno';
```

| cliente | id_pedido | valor  | data       |
| ------- | --------- | ------ | ---------- |
| Bruno   | 2         | 320.50 | 2026-02-15 |
| Bruno   | 4         | 499.99 | 2026-04-20 |