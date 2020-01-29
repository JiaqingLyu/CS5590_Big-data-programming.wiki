# Lesson Plan #1

## Load the file in hadoop hdfs
command: Hadoop fs -cat <br/>
![](https://github.com/JiaqingLyu/Lib3_Hack/blob/master/1.png)
## Append the second file to the first file
command: hdfs dfs appendToFile <br/>
![](https://github.com/JiaqingLyu/Lib3_Hack/blob/master/2.png)
## Visualize file with Hue
view files with Hue:<br/>
![](https://github.com/JiaqingLyu/Lib3_Hack/blob/master/3.png)
## Head and tail lines of the combined file
command: Hadoop fs -cat <file> |head/tail<br/>
![](https://github.com/JiaqingLyu/Lib3_Hack/blob/master/5.png)
![](https://github.com/JiaqingLyu/Lib3_Hack/blob/master/4.png)
## Create a new text file loaded into hdfs and try to append all three datasets
command: hdfs dfs appendToFile <file1> /dir
The new.txt is the new combined file.
![](https://github.com/JiaqingLyu/Lib3_Hack/blob/master/6.png)
