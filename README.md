# 天池 SQL 训练营 · 学习笔记

<p align="center">
  <a href="https://awesome639.github.io/repos.html"><img src="https://img.shields.io/badge/Repo%20map-13%20public-3D6BFF?style=flat-square" alt="Repo map"></a>
  <a href="https://awesome639.github.io/"><img src="https://img.shields.io/badge/Site-awesome639.github.io-12D6C4?style=flat-square" alt="Site"></a>
  <a href="https://github.com/AWEsome639"><img src="https://img.shields.io/badge/Profile-AWEsome639-2C5BFF?style=flat-square" alt="Profile"></a>
</p>

<p align="center">
  <img src="https://aka.doubaocdn.com/s/bOjJHRM4od" width="100%" alt="几层等轴测细线表格叠放，一行被光带切开">
</p>

> 阿里云天池「龙珠计划」SQL 训练营学习打卡
> 12 天 / 24 小时 / 6 个任务，从 MySQL 基础到进阶操作

---

## Task 01 · 初识数据库与 SQL

**数据库是什么**

数据库（Database）是按照一定结构组织、存储和管理数据的仓库。相比用 Excel 表格管理数据，数据库的优势在于：

- 支持海量数据（百万级、亿级行）
- 多人并发访问且保证一致性
- 通过 SQL 语言精确查询，不用手工翻找
- 有事务机制，保证数据不丢不脏

**关系型数据库与表**

关系型数据库把数据存成一张张**二维表**：

| 概念 | 含义 | 例子 |
|---|---|---|
| 表（table） | 一类数据的集合 | `product` 商品表 |
| 行（row / record） | 一条具体记录 | 某个商品的完整信息 |
| 列（column / field） | 一种属性 | `product_price` |
| 主键（primary key） | 唯一标识一行 | `product_id` |

**SQL 的分类**

| 类别 | 全称 | 常用语句 |
|---|---|---|
| DDL | 数据定义语言 | `CREATE` / `DROP` / `ALTER` |
| DML | 数据操纵语言 | `INSERT` / `UPDATE` / `DELETE` |
| DQL | 数据查询语言 | `SELECT` |
| DCL | 数据控制语言 | `GRANT` / `REVOKE` |

**第一条查询**

```sql
SELECT product_id, product_name, sale_price
FROM product;
```

`SELECT` 后面写要哪些列，`FROM` 后面写从哪张表取。`*` 表示全部列：

```sql
SELECT * FROM product;
```

**建表与插入**

```sql
CREATE TABLE product (
  product_id     CHAR(4)        NOT NULL,
  product_name   VARCHAR(100)   NOT NULL,
  product_type   VARCHAR(32)    NOT NULL,
  sale_price     INTEGER,
  purchase_price INTEGER,
  reg_date       DATE,
  PRIMARY KEY (product_id)
);

INSERT INTO product VALUES
  ('0001', 'T恤',   '衣服',     1000, 500,  '2009-09-20'),
  ('0002', '打孔器', '办公用品',  500,  320,  '2009-09-11'),
  ('0003', '运动T恤', '衣服',     4000, 2800, NULL);
```

要点：
- `NOT NULL` 约束该列不能为空
- `PRIMARY KEY` 声明主键，主键值唯一且非空
- 字符串用单引号，数字不用引号，`NULL` 表示「未知」

---

## Task 02 · 查询与排序

**WHERE：按条件筛选行**

```sql
SELECT product_name, product_type
FROM product
WHERE product_type = '衣服';
```

比较运算符：`=` `<>`（不等于） `>` `>=` `<` `<=`

**逻辑运算符**

```sql
-- AND：两个条件都成立
SELECT * FROM product
WHERE product_type = '办公用品' AND sale_price >= 500;

-- OR：任一条件成立
SELECT * FROM product
WHERE product_type = '衣服' OR sale_price <= 500;

-- NOT：取反
SELECT * FROM product
WHERE NOT sale_price >= 1000;
```

⚠️ `AND` 的优先级高于 `OR`，混用时务必加括号：

```sql
WHERE (product_type = '衣服' OR product_type = '办公用品')
  AND sale_price >= 1000
```

**NULL 要单独判**

`NULL` 不能用 `=` 比较，必须用 `IS NULL` / `IS NOT NULL`：

```sql
SELECT * FROM product WHERE purchase_price IS NULL;
```

**聚合函数**

| 函数 | 作用 |
|---|---|
| `COUNT` | 计数 |
| `SUM` | 求和 |
| `AVG` | 平均 |
| `MAX` / `MIN` | 最大 / 最小 |

```sql
SELECT COUNT(*)        AS 行数,
       SUM(sale_price) AS 销售总额,
       AVG(sale_price) AS 平均售价,
       MAX(sale_price) AS 最高价,
       MIN(sale_price) AS 最低价
FROM product;
```

**`COUNT(*)` 与 `COUNT(列名)` 的区别**：前者数行（含 NULL），后者只数该列非 NULL 的行。

**GROUP BY：分组汇总**

```sql
SELECT product_type,
       COUNT(*)        AS 商品数,
       SUM(sale_price) AS 销售总额
FROM product
GROUP BY product_type;
```

执行顺序：`FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY`

**HAVING：给分组结果加条件**

```sql
SELECT product_type, SUM(sale_price) AS total
FROM product
GROUP BY product_type
HAVING SUM(sale_price) > 1000;
```

⚠️ `WHERE` 过滤**行**，`HAVING` 过滤**组**。聚合函数不能写在 `WHERE` 里。

**ORDER BY：排序**

```sql
SELECT product_name, sale_price
FROM product
ORDER BY sale_price DESC;   -- DESC 降序，ASC 升序（默认）
```

多列排序：前面的列相同时，按后面的列排

```sql
ORDER BY product_type ASC, sale_price DESC;
```

---

## Task 03 · 复杂查询

**视图（VIEW）**

视图是保存起来的「查询」，本身不存数据：

```sql
CREATE VIEW product_sum AS
SELECT product_type, SUM(sale_price) AS sum_price
FROM product
GROUP BY product_type;

SELECT * FROM product_sum;
```

好处：① 把复杂查询封装成一张「表」 ② 不必重复写同样的 `SELECT` ③ 可以只暴露部分列。

**子查询**

把一个查询的结果当作另一个查询的输入：

```sql
-- 查出销售单价高于平均单价的商品
SELECT product_name, sale_price
FROM product
WHERE sale_price > (SELECT AVG(sale_price) FROM product);
```

**关联子查询**：子查询里引用外层查询的表

```sql
-- 每个商品类别中，高于该类平均价的商品
SELECT product_type, product_name, sale_price
FROM product AS p1
WHERE sale_price > (
  SELECT AVG(sale_price)
  FROM product AS p2
  WHERE p1.product_type = p2.product_type
);
```

**标量子查询**：返回单个值（一行一列），可用在任何需要值的位置：

```sql
SELECT product_name, sale_price,
       (SELECT AVG(sale_price) FROM product) AS avg_price
FROM product;
```

**CASE 表达式**

```sql
SELECT product_name,
       CASE WHEN sale_price <= 1000 THEN '低档'
            WHEN sale_price <= 3000 THEN '中档'
            ELSE '高档'
       END AS price_level
FROM product;
```

---

## Task 04–06 · 进阶操作要点速记

**表的联结（JOIN）**

```sql
-- INNER JOIN：只保留两表都匹配的行
SELECT p.product_name, s.shop_name
FROM product AS p
INNER JOIN shop_product AS sp ON p.product_id = sp.product_id
INNER JOIN shop AS s        ON sp.shop_id   = s.shop_id;

-- LEFT JOIN：保留左表全部行，右表没有的补 NULL
SELECT * FROM product AS p
LEFT JOIN shop_product AS sp ON p.product_id = sp.product_id;
```

**窗口函数**

不改变行数，在每一行上算出「分组统计值」：

```sql
SELECT product_type, product_name, sale_price,
       RANK() OVER (PARTITION BY product_type ORDER BY sale_price DESC) AS rk
FROM product;
```

常用：`ROW_NUMBER`（连续编号）/ `RANK`（并列跳号）/ `DENSE_RANK`（并列不跳号）/ `SUM() OVER`（累计）。

**INSERT / UPDATE / DELETE**

```sql
INSERT INTO product VALUES ('0008', '圆珠笔', '办公用品', 100, NULL, '2009-11-11');

UPDATE product SET sale_price = sale_price * 1.1 WHERE product_type = '办公用品';

DELETE FROM product WHERE sale_price < 100;   -- ⚠️ 一定带 WHERE
```

**事务**

把多条语句打包执行，要么全成功，要么全回滚：

```sql
START TRANSACTION;
UPDATE product SET sale_price = sale_price - 100 WHERE product_id = '0001';
UPDATE product SET sale_price = sale_price + 100 WHERE product_id = '0002';
COMMIT;    -- 确认；若中途出错用 ROLLBACK 撤销
```

**索引**

给经常出现在 `WHERE` / `JOIN` / `ORDER BY` 里的列建索引，能大幅提速：

```sql
CREATE INDEX idx_product_type ON product(product_type);
```

代价：占空间、拖慢写入。所以要建在**查询频繁、区分度高**的列上。

---

## 学习收获

1. **SQL 是「声明式」的**——只说「我要什么」，怎么取由数据库决定，这点和写 Python 循环完全不同。
2. **执行顺序要背下来**：`FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY`。很多「为什么报错」的问题看这个顺序就明白了（比如 `WHERE` 里不能写聚合函数）。
3. **`NULL` 是个坑**：`NULL = NULL` 结果是 `NULL` 而非 `TRUE`，判断必须用 `IS NULL`。
4. **窗口函数是分水岭**：会了它，排名 / 累计 / 环比这类问题一行就能写完，不用写自联结。
5. **`DELETE` / `UPDATE` 一定要先 `SELECT` 同样的 `WHERE` 确认行数**，再执行。

---

## 同一个问题，三种写法

「每个类别里最贵的那件商品」这件事，这页前面记过的三种手段都能写。挑哪种不取决于对错，取决于你要读还是要跑：

| 写法 | 语句骨架 | 换来什么 | 代价 |
|---|---|---|---|
| 关联子查询 | 外层逐行，内层按 `p1.product_type` 回查该类最高价 | 语义最直白，一段话就能讲清逻辑 | 外层每行跑一次内层，行数一多就慢 |
| 窗口函数 | `RANK() OVER (PARTITION BY product_type ORDER BY sale_price DESC)`，再在外层筛 `rk = 1` | 只扫一遍表，行数不变，全部写在一层里 | 外面得再套一层，初读要绕一下 |
| `JOIN` 加中间表 | 先 `GROUP BY` 取各类最高价，再按（类别，价格）联回原表 | 中间结果看得见，出问题好排查 | 多占一份临时空间，价格并列时会带出多行 |

三条路给出同一个答案，差别只在读起来顺不顺、跑起来快不快。我自己复习的顺序是：先用关联子查询确认自己真懂了逻辑，再换成窗口函数落地，最后到了需要留一份中间结果给别人的场合才用 `JOIN`。

<p align="center">
  <img src="https://aka.doubaocdn.com/s/eCHzl1DXJc" width="100%" alt="三条极细折线从不同方向出发，各穿过一枚薄玻璃小方片，最终汇到右端同一枚薄荷绿光点">
</p>

三条入口，一枚落点：写法可以换，答案只有一个。外链为 30 天签名票据，到期需替换。

---

## 十二天，收成一份笔记

<p align="center">
  <img src="https://aka.doubaocdn.com/s/ANxJAVwBLj" width="100%" alt="几层薄的半透明片向右收束成一条被薄荷绿照亮的长条">
</p>

每天一条打卡，最后压成这一份：前面按 Task 顺序排语法，最后只留五条真会踩的坑。
复习时不建议从头读——先看上面那五条，再回对应 Task 查具体写法，这样十二天压出来的东西三分钟就能走一遍。

---

*本笔记为阿里云天池 SQL 训练营学习打卡内容。*

## License

MIT — see [LICENSE](LICENSE).
