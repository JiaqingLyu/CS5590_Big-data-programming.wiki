# Matrix multiplication

## 1. The matrix M and N
### The first M/N means the matrix's name; the second col means the row_number and the third col means the col_number, the last col means the value of this element.
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP3/ScreenShots/1.png)
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP3/ScreenShots/2.png)

## 2. The mapping method
### In this mapping program, the matrix will be transformed into pairs: <<i,k><M/N,j,val>>; <br/>
In this way, it reduces the computing times for the future steps.
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP3/ScreenShots/3.png)

## 3. The reduce method
### By using the pairs produced by the mapping method, reduce method helps to sort them by rows and put into different 2 hashmaps, then compute each pair and sum them up to get the cells' value.
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP3/ScreenShots/4.png)

### 4. The coming out result
![](https://github.com/JiaqingLyu/CS5590_Big-data-programming/blob/master/ICP3/ScreenShots/5.png)

