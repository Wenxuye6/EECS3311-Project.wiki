For Iteration 1 only

We make a system login and user registration record, the administrator can use the membership button to register new users

**membership class**

For membership class, there are three methods, which are called typeInformation, fundCheck, bodyCheck, and showMemberCard.
The basic logic of the first method type information is to get the user's personal information like name, gender, age, and so on. Before the user enters the membership system, it will show the remaining fund and check whether the user wants to add money to their account. If the user does not have enough money in his account, the system will not let the user pass the system. 

The basic logic of the second method fundCheck is there are three different levels of price for different ages, under 18 years old cost $25, those over 55 years old cost $15, and 18-55 years old cost $35. Every month, the system will deduct their money and get the remaining fee.

The basic logic of the Third method bodyCheck is to get input of height and weight from a user and calculate the body fat rate base on those data. The calculated formula for calculating bod fat rate is weight/height^2. After we get the rate, we can use the if-else format to identify the body condition of the user. 

This basic logic of the fourth method showMemberCard is print the basic information of the user and the remaining fund.   
**Here is the link of the class:**
[Membership class](https://github.com/Wenxuye6/EECS3311-Project/blob/main/src/Membership.java)