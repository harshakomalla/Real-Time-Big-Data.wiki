Lab Assignment2:

Question:
Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions. 

Usecase: I have taken the input usecase as file of employers present in a particular working organization, their details such as first name, joined year in the organization, county etc. I have split the input data into two parts and then mapped the data based on the county they belong to. The distinct county's are counted using Distinct Count action. The data which is divided into two parts is again considered and Filter action is performed on the data based on a particular name. This Filter action gives the output of similar name details and the output is counted with count action.  


map reduce diagram:
![](https://www.dropbox.com/s/fgovuy0zrc65qru/Lab2%20image.PNG?dl=0)

https://www.dropbox.com/s/fgovuy0zrc65qru/Lab2%20image.PNG?dl=0