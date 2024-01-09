What is CRUD?
it is a acronym for Create, Read, Update, Delete
```sql
/* create a table where it is possible to have data in it With is create function usees the create function*/
create table names(
)

/*delete is use to remove data rom the table*/
DELETE FROM table_name WHERE condition;

/*Update is to alter the hole table or individiual data in the table*/
UPDATE table_name
SET column1 = value1, column2 = value2,
WHERE condition;

/*select * from is use to get the data in the table it is a read function*/
SELECT * FROM Customers;

/* order by key word sort number by lowest to higest*/
SELECT * FROM Products
ORDER BY Price;
```