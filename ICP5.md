# ICP5 
## 1. Use Sqoop to import and export mySQL Tables to HDFS.
### sudo service mysqld start
### mysql -u root -pcloudera
### create database db1; use db1;
### create table acad(emp_id INT NOT NULL AUTO_INCREMENT, emp_name VARCHAR(100),emp_sal INT, PRIMARY KEY(emp_id));
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP5/Screenshots/1.jpg)
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP5/Screenshots/2.jpg)
### insert into acad values(5,"sanam",50000),(6,"opra",600000),(7,"yella",700000);
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP5/Screenshots/3.jpg)
### sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table acad --m 1
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP5/Screenshots/4.jpg)
### hadoop fs -ls;hadoop fs -cat acad/*
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP5/Screenshots/5.jpg)
## 2.Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases
### hive -f tables-schema.hql
### Show tables;

Describe users;
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP5/Screenshots/6.jpg)
### create table emp (empid INT, emp_name STRING) row format delimited fields terminated by ',' lines terminated by '\n' stored as textfile;
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP5/Screenshots/7.jpg)
###  load data inpath 'acad/' into table emp;
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP5/Screenshots/8.jpg)

### Select * from emp;
### create table empNew(empid INT,emp_name VARCHAR(100));
### sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table empNew --export-dir /user/hive/warehouse/emp -m 1
### Select * from empNew;

![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP5/Screenshots/9.jpg)

## 3. Perform three queries from databases

### create table dividends(date DATE NOT NULL, num VARCHAR(255));
### load data infile'/home/cloudera/Desktop/dividends.csv' into table dividends fields terminated by ',' lines terminated by '\n';
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP5/Screenshots/3-1.jpg)
### sqoop import --connect jdbc:mysql://localhost/db2 --username root --password cloudera --table dividends --m 1
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP5/Screenshots/3-2.jpg)
### hive -f tables-schema.hql

### create table newI(date DATE, num VARCHAR(255))row format delimited fields terminated by ',' lines terminated by '\n' stored as textfile;

### load data inpath 'dividends/' into table newI;
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP5/Screenshots/3-3.jpg)

### Select num,count(1) as count from newI group by num order by num;
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP5/Screenshots/3-4.jpg)





