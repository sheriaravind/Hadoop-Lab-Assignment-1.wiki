                                 Programming with Big Data – Lab Assignment 1

Name: Aravind Sheri, Class-ID – 18, Team - 6
Name: Dileep Kumar, Class – ID – 3, Team - 6

Problem Statement: Map Reduce code for finding the mutual friends of the users from the data of users and their list of friends.
Approach: Separate tasks are done in Mapper and Reducer phase:
Mapper Phase:
•	Data is read from the input file and split the data into key value pairs.
•	Input file consists of the user and users friends in a line.
•	Splits the data and produces the key as two users and the value as first user friends list and with the same key value has the data as second user friend list in the list.
Reducer Phase:
•	Data from the Mapper phase is read as the input data and it will produces the common friend list between two users.
•	It finds the common friends between two identical key values and their corresponding friends list.
•	Keys and the friends list are stored in the dictionary and the output will be printed through iterating through the dictionary.
Input: Input is given in the below format in a file.
 
![](https://raw.githubusercontent.com/sheriaravind/Hadoop-Lab-Assignment-1/master/Source/Screenshots/Input.PNG)

Mapper Code:
![](https://raw.githubusercontent.com/sheriaravind/Hadoop-Lab-Assignment-1/master/Source/Screenshots/Mapper.PNG) 
Functionality:
•	Input is loaded into the HDFS and it will be passed to the Mapper code and mapper code will run on each input data split to achieve parallelism.
•	Each line consists of user and the user friends list separated by ‘->’.
•	Each line will split into user and friends and assign to user and friends variables in the code.
•	Friends is then converted into list and iterate through the list and produces the key value pair of user and friend.
•	The result is then printed in key value pairs so that the reducer will run on the output produced by the mapper.
Reducer Code:
 ![](https://raw.githubusercontent.com/sheriaravind/Hadoop-Lab-Assignment-1/master/Source/Screenshots/Reducer.PNG)
Functionality:
•	The key value pairs produced by the mapper code will be the input for the reducer phase.
•	An empty dictionary is created, and each line are then iterated and split the data into key and values.
•	We check if the key is present in the dictionary keys:
•	If it exists in the dictionary keys, we will compare the existing list in the dictionary and the list with respect to the key in the line and get the common elements and add to the dictionary.
•	 The dictionary will contain the keys as the user pair and the values is the list of common friends.
•	We will iterate through the dictionary items and print the keys and lists.
Job Run:
•	The input data is pushed into the HDFS and work on the data to produce the output.
•	Hadoop-Streaming.jar in the Hadoop is used to run the Map Reduce code on the input data.
•	Command: hadoop jar /usr/local/hadoop-2.9.0/share/hadoop/tools/lib/hadoop-streaming-2.9.0.jar -mapper mapper.py -reducer reducer.py -file /home/aravind/PycharmProjects/MapReduce/mapper.py  -file /home/aravind/PycharmProjects/MapReduce/reducer.py -input /frndsinput -output /frndsoutput9
 
![](https://raw.githubusercontent.com/sheriaravind/Hadoop-Lab-Assignment-1/master/Source/Screenshots/Command.PNG)
•	The above screenshot shows the Hadoop command to run the Map Reduce code on the input data.
•	The data will be split into parts internally and Map Reduce code will run on each part of the data and produces the data for the reducer.
•	We need to provide an output directory for the output file to be store.
•	We can do the CAT command to visualize the output.
•	The below screenshot shows the running of the Hadoop Map Reduce jobs and the various tasks that are worked on the data.
•	We can get all the data that is done internally.
 ![](https://raw.githubusercontent.com/sheriaravind/Hadoop-Lab-Assignment-1/master/Source/Screenshots/JobRun.PNG)

Output: Below is the output screenshot for the above Map Reduce code and the input data.
 ![](https://raw.githubusercontent.com/sheriaravind/Hadoop-Lab-Assignment-1/master/Source/Screenshots/Output.PNG)
•	The above screenshot shows the output with mutual friends between the users.
•	This way it is easier to pull the data quickly and efficiently when millions of users do a query.

Problem Statement: Create tables and data in Cassandra and HBase and write the queries on the data on the below use case.
Use Case: Coursera
•	Coursera is an online learning portal where a learner will enroll into a course which are provided by various universities and learn the stuff.
•	The database consists of huge data of the learner and the various activities recorded for the user for various predictions and statistics which will be very much helpful to create new courses and take the special care for the students enrolled in the course.
•	Retrieving and managing the data quickly and efficiently will make a huge difference in the actions.
Data:
•	Coursera consists of various courses and their data and it also contains the user data and the enrolled subjects which he is into so that coursera will make suggestions based upon his interests etc.
•	User ID is the unique key which will be assigned to each and every user so that it will be useful in retrieving the data.
•	Every user will enroll into various courses and each course will consists of a unique course id ti get the details easily.
•	Learner will contain some personal data so that we can make predictions based on the location and geography and also interests.
Cassandra:
•	Key Space Test is created, and we will use the Test to create all the data and the actions to perform.
•	Table Learner is created using create table and the columns as id (Primary Key), Course ID, Country, learner name, status, enrolled date, profession.
•	Data is inserted into the Learner table using insert command.
•	Various user data is inserted into the table.
Table and Data:
 ![](https://raw.githubusercontent.com/sheriaravind/Hadoop-Lab-Assignment-1/master/Source/Screenshots/Cassandra/Table.PNG)
Queries:
1.	Count total number of Learners:
Query: select count(id) from Learner;
 ![](https://raw.githubusercontent.com/sheriaravind/Hadoop-Lab-Assignment-1/master/Source/Screenshots/Cassandra/Count_Learners.PNG)
2.	Get the data from Learner where for a particular course and status is enrolled.
Query: cqlsh:test> select * from Learner where course_id = 201 and status = 'Enrolled' allow filtering;
 
![](https://raw.githubusercontent.com/sheriaravind/Hadoop-Lab-Assignment-1/master/Source/Screenshots/Cassandra/Course.PNG)
3.	Get the learners data whose status is Enrolled.
Query: cqlsh:test> select id, course_id, learner_name from Learner where status = 'Enrolled' allow filtering;
 ![](https://raw.githubusercontent.com/sheriaravind/Hadoop-Lab-Assignment-1/master/Source/Screenshots/Cassandra/Enrolled.PNG)

4.	Get the count of Learners data who are from USA.
Query: cqlsh:test> select count(id) from Learner where country='USA' allow filtering;
 ![](https://raw.githubusercontent.com/sheriaravind/Hadoop-Lab-Assignment-1/master/Source/Screenshots/Cassandra/People%20from%20USA.PNG)
HBase:
1.	Created the table Learner and the column families as Course and Personal.
2.	Course column family contains Id, Date, Status as sub columns.
3.	Personal column family contains Name, Country and Profession as sub columns.
4.	We can get the data from the column families and get quickly.

Table:
![](https://raw.githubusercontent.com/sheriaravind/Hadoop-Lab-Assignment-1/master/Source/Screenshots/Hbase/Table.PNG)
Queries:
1.	Get the count of total Learners.
Query: count ‘Learner’
 
![](https://raw.githubusercontent.com/sheriaravind/Hadoop-Lab-Assignment-1/master/Source/Screenshots/Hbase/Count.PNG)
2.	Get the details of a particular Learner.
Query: hbase(main):024:0> get 'Learner', '101'
 
![](https://raw.githubusercontent.com/sheriaravind/Hadoop-Lab-Assignment-1/master/Source/Screenshots/Hbase/Learner.PNG)
3.	Get the particular sub column value of a Leraner.
Query: hbase(main):025:0> get 'Learner', '101', {COLUMN=>'Personal:name'}
![](https://raw.githubusercontent.com/sheriaravind/Hadoop-Lab-Assignment-1/master/Source/Screenshots/Hbase/John.PNG) 


HBase and Cassandra:
1.	Tables in Cassandra are created like a relational database and the queries look like the same and the retrieval of the data is easy.
2.	HBase will save the data in column families and column families consists of sub columns and we can retrieve the whole data that belongs to a particular column family.
3.	The data in HBase is well organized and the retrieval is very fast.
Below are the table and the data for the Learners:
Cassandra:
 ![](https://raw.githubusercontent.com/sheriaravind/Hadoop-Lab-Assignment-1/master/Source/Screenshots/Cassandra/Table.PNG)

HBase:
 ![](https://raw.githubusercontent.com/sheriaravind/Hadoop-Lab-Assignment-1/master/Source/Screenshots/Hbase/Table.PNG)

