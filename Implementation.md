# Lab Id: 6_1
## Introduction:
     Understood the given code in which we have used GET POST PUT methods and inserted book details into Mongodb by creating cluster, collection and database.
## Implementation:
![image](https://user-images.githubusercontent.com/60243183/78045691-40c76080-7344-11ea-81bd-ba8dfd3080d9.png)

![image](https://user-images.githubusercontent.com/60243183/78045721-4a50c880-7344-11ea-8643-9502e1e0fb10.png)
•	We used commands ‘node app.js’ and ‘node www’ to run the code 

![image](https://user-images.githubusercontent.com/60243183/78045782-5b013e80-7344-11ea-84eb-4748ea8b5c1d.png)
•	We page is hosted in the port ‘3000’

![image](https://user-images.githubusercontent.com/60243183/78045825-65bbd380-7344-11ea-8f54-3081a5e63b70.png)
•	We can give the book details here, after providing the details, click on submit button to submit the book details.

![image](https://user-images.githubusercontent.com/60243183/78045878-73715900-7344-11ea-8f91-61fde77622e1.png)
•	After clicking on submit button we will get an option to edit or delete the book

![image](https://user-images.githubusercontent.com/60243183/78045908-7cfac100-7344-11ea-803a-9557d280b87c.png)
•	Provided book can be seen in the main page

## Mongo dB cluster:
![image](https://user-images.githubusercontent.com/60243183/78045938-8a17b000-7344-11ea-9911-8343c7a19e95.png)
• Above image is the MongoDB Atlas page, where we need to login to create the cluster.

![image](https://user-images.githubusercontent.com/60243183/78045964-9439ae80-7344-11ea-8430-c9ded1dd502a.png)
• Click on the create cluster so that cluster will be created

![image](https://user-images.githubusercontent.com/60243183/78045995-a0257080-7344-11ea-9cf8-03bc4743d6b5.png)
• Once the cluster is created click on the connect option to connect to the cluster.

![image](https://user-images.githubusercontent.com/60243183/78046024-a9aed880-7344-11ea-9493-0c2f773238c9.png)
• Choose the connection method as connect your application

![image](https://user-images.githubusercontent.com/60243183/78046065-b29faa00-7344-11ea-910f-fd2258e5e258.png)
• Give the ip address as 0.0.0.0/0 -- which can the accessible anywhere.Provide username and password 

![image](https://user-images.githubusercontent.com/60243183/78046100-baf7e500-7344-11ea-9dbe-995f7c1b937b.png)
• Copy the connection string and paste it in the app.js file 

![image](https://user-images.githubusercontent.com/60243183/78046125-c3502000-7344-11ea-8138-86574ab6b871.png)
•In the above code, Connection string is pasted in the app.js code along with the password to store the data in mongodb

![image](https://user-images.githubusercontent.com/60243183/78046152-cba85b00-7344-11ea-922f-96d433eacc07.png)
• In the above code we have used collection: ‘user-dates’—which will create collection in the database. 

![image](https://user-images.githubusercontent.com/60243183/78046182-d531c300-7344-11ea-9fbb-32f4376a0a10.png)
• Collection DB user-dates has been created and loaded the book details successfully. 
