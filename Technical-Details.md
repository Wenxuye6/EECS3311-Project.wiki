The overall architectural model we use for this gym management system application is the -View-Controller (MVC) design pattern, and then we have a basic user interface implemented using JButton, JTextField, and JLabel
![mainpage](https://user-images.githubusercontent.com/122643293/217954314-3d822b98-109b-4691-a7d3-56e98459147e.png)

There is currently another user login screen which is also implemented using JButton + JLabel
![image](https://user-images.githubusercontent.com/122643293/217957055-7cca6668-180d-47ac-a4f8-a4630ac35eed.png)


The data structures used in our programs, We use arrays to store and manage data, there is also some user data we use information from the MySQL database to hold the data.

How the program handles exceptions and errors is that the code inside the try block is executed, and if an exception of type ExceptionType is thrown, it is caught by the catch block, which contains the code to handle the exception. The finally block contains code that is always executed, whether an exception is thrown or not. This keeping the program running in a stable state

We set up mysql in a way that users cannot modify the content of the administrator's rights, which ensures the security of the program