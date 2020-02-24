# ICP4 Hive
## 1.Create Hive Tables and Perform Queries for Use Case based on Petrol Data.

create table petrol (distributer_id STRING, distributer_name STRING, amt_IN String, amy_OUT STRING, vol_IN INT, vol_OUT INT, year INT) row format delimited fields terminated by ',' stored as textfile;<br/>
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP4/ScreenShots/1.jpg)

### 1)In real life what is the total amount of petrol in volume sold by every distributor?
load data local inpath '/home/cloudera/Desktop/petrol.txt' into table petrol;
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP4/ScreenShots/2.jpg)


### 2)Which are the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually?
SELECT distributer_name, SUM(vol_OUT) FROM petrol GROUP BY distributer_name;
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP4/ScreenShots/3.jpg)

### 3)Find real life 10 distributor name who sold petrol in the least amount.
SELECT distributer_id, vol_OUT FROM petrol order by vol_OUT desc limit 10;
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP4/ScreenShots/4.jpg)

### 4)Try One yourself: show all distributer ids.
SELECT distributer_id FROM petrol;
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP4/ScreenShots/5.jpg)




## 2.Create Hive Tables and Perform Queries for Use Case based on Olympics Data.
 CREATE table olympic (athelete STRING, age INT, country STRING, year STRING, closing STRING, sport STRING, gold INT, silver INT, bronze INT, total INT) row format delimited fields terminated by '\t' stored as textfile;<br/>
load data local inpath'/home/cloudera/Desktop/olympic_data.csv' into table olympic;
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP4/ScreenShots/2-1.jpg)


### 1)Using the dataset list the total number of medals won by each country in swimming.
select country,SUM(total) from olympic where sport = "Swimming" GROUP BY country;
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP4/ScreenShots/2-2.jpg)

### 2)Display real life number of medals India won year wise.
select year,SUM(total) from olympic where country = "India" GROUP BY year; 
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP4/ScreenShots/2-3.jpg)

### 3)Find the total number of medals each country won display the name along with total medals.
select country,SUM(total) from olympic GROUP BY country;
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP4/ScreenShots/2-3.jpg)

### 4)Find the real life number of gold medals each country won.

select country,SUM(gold) from olympic GROUP BY country;
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP4/ScreenShots/2-4.jpg)

### 5)Try One yourself
select year,SUM(total) from olympic where country = "China" GROUP BY year; 
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP4/ScreenShots/2-5.jpg)



## 3.Create Hive Tables and Perform Queries for Use Case based on Movielens dataset which has 3 datasets as movies, users and ratings.

### 1)Create 3 tables called movies, ratings and users. Load the data into tables.

create table movies(movieID INT,title STRING, genres STRING) row format delimited fields terminated by ',' stored as textfile;
<br/>
create table users(user_id INT, gender STRING, age INT, occupation INT, zip_code STRING) row format delimited fields terminated by ',' stored as textfile; 
<br/>
create table rating(userID INT, movieID INT, rating STRING, timestamp STRING) row format delimited stored as textfile;
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP4/ScreenShots/3-1.jpg)
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP4/ScreenShots/3-2.jpg)
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP4/ScreenShots/3-3.jpg)


### 2)For movies table:–List all movies with genre of movie is “Action” and “Drama”
select title,genres from movies where(genres like '%DRAMA' OR genres like 'Action%') limit 10;
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP4/ScreenShots/3-4.jpg)

### 3)For Ratings table:–List movie ids of all movies with rating equal to 5.
select movieID from rating where rating=5 limit 10;
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP4/ScreenShots/3-5.jpg)


### 4)Find top 11 average rated "Action" movies with descending order of rating.–( Hint: Need to perform join operation on Movies and Ratings table)
select m.title,r.rating from movies m JOIN rating r ON (m.movieID=r.movieID) where (m.genres like 'Action%') order by r.rating desc limit 11;
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP4/ScreenShots/3-6.jpg)
# Conclusion
### Hive is like a SQL in hadoop.