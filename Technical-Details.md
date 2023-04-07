The overall architectural model we use for this gym management system application is the -View-Controller (MVC) design pattern, and then we have a basic user interface implemented using JButton, JTextField, and JLabel
![3](https://user-images.githubusercontent.com/122643293/218130422-80ca0ed4-de11-4abf-b81c-400aad164ed4.png)


There is currently another user login screen which is also implemented using JButton + JLabel
![1](https://user-images.githubusercontent.com/122643293/218130207-0dbb73c2-b699-4b1a-831f-1cb3c4f40d5e.png)
![2](https://user-images.githubusercontent.com/122643293/218130295-758e4da0-0ca0-4866-bbe4-88afba98155a.png)



The data structures used in our programs, We use arrays to store and manage data, there is also some user data we use information from the MySQL database to hold the data.

How the program handles exceptions and errors is that the code inside the try block is executed, and if an exception of type ExceptionType is thrown, it is caught by the catch block, which contains the code to handle the exception. The finally block contains code that is always executed, whether an exception is thrown or not. This keeping the program running in a stable state

We set up mysql in a way that users cannot modify the content of the administrator's rights, which ensures the security of the program



For iteration2 update:

![1](https://user-images.githubusercontent.com/122643293/224195495-5d012b9f-a328-4d88-a4aa-068c44ed086b.png)

Here we have used the multi-selection in swing to allow you to select different users for registration


![2](https://user-images.githubusercontent.com/122643293/224203402-fe76aad8-6c40-4d65-986d-cb4457532d61.png)

The home page has been updated a little to differentiate between the button area and the display area. Also updated to show different user methods in different user settings

![3](https://user-images.githubusercontent.com/122643293/224241372-9ad775de-a826-4f84-ac8b-3a09f6a9dacc.png)

For example, if we now have a course called HERO, select the course and click delete, the course will disappear from the table and all other users will not be able to query the course, it will be synchronized directly in the database

![4](https://user-images.githubusercontent.com/122643293/224241998-c944626d-9bea-4ea4-8426-f369aeae1bfc.png)

When creating an account, you will not be allowed to create an account if the requirements are not filled

![5](https://user-images.githubusercontent.com/122643293/224242275-4c75ec52-c472-4c61-aaea-9d8e5f77a1a0.png)
![6](https://user-images.githubusercontent.com/122643293/224242286-fc3911ef-efc2-4e21-a765-2f5de26efae1.png)

The creation of accounts is also synchronized directly in the database. use JDBC connection to connect your Java classes to the DB, in your persistent laver



For iteration3 update:

![1](https://user-images.githubusercontent.com/122643293/230544951-3f96fedb-a4da-4502-9923-84e6023ad4e6.png)

We have added a new equipment system and connected to the database.

![2](https://user-images.githubusercontent.com/122643293/230545129-8090a6ce-399f-4dc4-8bd5-816cc7006c91.png)

The BMI calculation is carried out automatically. BMI will be updated automatically when you make changes to the data

![3](https://user-images.githubusercontent.com/122643293/230545513-700106f4-6b87-43b8-ba35-0864f6d64905.png)
![4](https://user-images.githubusercontent.com/122643293/230545521-92316aa4-668f-4401-8f12-9d9d974d6549.png)

The fund will also be automatically updated after the course is selected again