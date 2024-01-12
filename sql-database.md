What is CRUD?
it is a acronym for Create, Read, Update, Delete
```sql
/* create a table where it is possible to have data in it With is create function usees the create function*/
create table names(
id /*always add a id row
)

/*delete is use to remove data rom the table*/
DELETE FROM table_name WHERE condition;

/*Update is to modify existing records in table*/
UPDATE table_name
SET column1 = value1, column2 = value2,
WHERE condition;

/* select * from is use to get the data in the table it is a read function*/
SELECT * FROM Customers;

/* order by key word sort number by lowest to higest*/
SELECT * FROM Products
ORDER BY Price;

/* this is a stored procedure*/
create procedure name
@name
@pass
@email
as 
begin 
insert into tablename(name,pass,email) 
values (@name,@pass,@email) end
/* a storedprocedure is a way to get connestion with a table with security and it is ther to be call agan and agan*/

CRUD – hvad står det for?
Create, Read, Update, Delete
sgl command to create, read, update, delete
create /*create data*/
INSET INTO  /*add data*/
SELECT * FROM /*read data*/
UPDATE /*update data*/
DELETE /*delete data*/
```