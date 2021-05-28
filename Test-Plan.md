









ÇANKAYA UNIVERSITY
FACULTY OF ENGINEERING
COMPUTER ENGINEERING DEPARTMENT


Test Plan, Test Design Specifications and Test Cases
Version 1


CENG 408
Innovative System Design and Development II

Integrating Digital Queue Line Order Screens Into Phone Application (Express)


•	Nadir Suhan İLTER 201611029
•	Can OZAL 201611043
•	Muhammed Talha ZAMBAK 201611043

Advisor: The name of your advisor
 
Table of Contents

1.	INTRODUCTION	1
1.1	Version Control	1
1.2	Overview	1
1.3	Scope	1
1.4	Terminology	1
2.	FEATURES TO BE TESTED	1
2.1	Login (LG)	1
2.2	Add User (AU)	1
3.	FEATURES NOT TO BE TESTED	2
4.	ITEM PASS/FAIL CRITERIA	2
4.1	Exit Criteria	2
5.	REFERENCES	2
6.	TEST DESIGN SPECIFICATIONS	3
6.1	Login (LG)	3
6.1.1 Subfeatures to be tested	3
6.1.2 Test Cases	3
6.2	Add User (AU)	4
6.2.1 Subfeatures to be tested	4
6.2.2 Test Cases	4
7.	Detailed Test Cases	5
7.1	LG.AD.01	5
7.2	LG.AD.02	5

 
1.	INTRODUCTION
1.1 	Version Control
Version No	Description of Changes	Date
1.0	First Version	May 22, 2010
		
		

1.2 	Overview
Data communication between server & client will be tested as like as failure handling with the system. System connection stress will be also tested. 

1.3 	Scope
This document will include test cases that we completed or we are going to complete. Also this document will have the cases that we are not going to test it yet. All the tests will be completed as soon as we publish the first prototype of the system. There will be a detailed explanations about tests cases itselfs and result.

1.4 	Terminology

Acronym	Definition
API	Application Programming Interface
IDE	Integrated Development Enviroment
APP	Application
	


2.	FEATURES TO BE TESTED
This section lists and gives a brief description of all the major features to be tested.  For each major feature there will be a Test Design Specification added at the end of this document. There will be a minor description for each major test that implemented.
2.1 	Login User (LU) 
Both on sides as client or terminal user, need to be login into server in order to use system.
2.2 	Register User (RU) 
There is no any available process to do without being a user on our system. Everyone that want to use our application need to be a registered user.

2.3 Order (ODR) 
As the most vital part of our system is giving an order. This process have two sides that need to checked as client that want to give an order and worker on restaurants that uses terminal of our system.

2.4 Terminal Flow (TF) 
This is the part of taking an order from client and display it where it belongs. Restaurants will be able to display client orders and send them a notification once their order is completed.


  

3.	FEATURES NOT TO BE TESTED
There are no any vital features remain that need to be tested.

4.	ITEM PASS/FAIL CRITERIA
If there is timeout, wrong output or application crash, test will be accepted as failure. Any performance issues will past the test in order to improve them.
4.1 	Exit Criteria
Completed tasks of system will be accepted as success, any performance issues occur will not affect the outcome. Any wrong output causes from tests will make it failure.
•	100% of the test cases are executed
•	90% of the test cases passed
•	All High and Medium Priority test cases passed

5.	REFERENCES
[1] 	SRS: https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Integrating-Digital-Queue-Line-Order-Screens-Into-Phone-Application-Express-/blob/main/SRS.docx
[2] 	SDD: https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Integrating-Digital-Queue-Line-Order-Screens-Into-Phone-Application-Express-/blob/main/sdd.docx


 
6.	TEST DESIGN SPECIFICATIONS


6.1 	Login User (LU)

6.1.1 Subfeatures to be tested
6.1.1.1	Restaurant (LU.R)
Terminal users as restaurant will be identified as L(ogin)U(ser).R(estaurant)
6.1.1.2	Client (LU.C)
Application users that want to give an order will be identified as L(ogin)U(ser).C(lient)

![t1](https://user-images.githubusercontent.com/49036494/119995972-d7d68980-bfd6-11eb-896d-3cf32e5821d8.png)



6.1.2 Test Cases
Here list all the related test cases for this feature

TC ID	Requirements	Priority	Scenario Description
LU.R.00	0.0	M	Enter valid required fields.
LU.C.00	0.0	M	Enter a valid user name and password
LU.C.01	0.0	M	Enter a valid user name and blank password
…			
			
6.2 	Register User (RU)

6.2.1 Subfeatures to be tested
6.2.1.1	Restaurant (RU.R)
Restaurant that want to display it’s menus are needed to be registered users.
6.2.1.2	Client (RU.C)
Any client that want to give an order must be a registered user.

![622](https://user-images.githubusercontent.com/49036494/119996526-867aca00-bfd7-11eb-96cc-c2b8d88e9044.png)



6.2.2 Test Cases
Here list all the related test cases for this feature

TC ID	Requirements	Priority	Scenario Description
RU.R.00	1.1	M	Add a restaurant user who is not already in db
RU.R.01	1.1	M	Add a restaurant user who already exist
RU.C 02	1.1	M	Add a client user who is not already in db
RU.C 03	1.1	M	Add a client user who already exist
	

 
6.1 	Order (ODR)

6.1.1 Subfeatures to be tested
6.1.1.1	Client (ODR.C)
Client need to complete order by scanning the qr code customize the order then send it.

6.1.2 Test Cases
Here list all the related test cases for this feature

TC ID	Requirements	Priority	Scenario Description
ODR.C 00	2.2	H	Scan the qr code.
ODR.C 01	2.2	H	Display the menu of the scanned restaurant.
ODR.C 02	2.2	M	Customize the order.
			
![612](https://user-images.githubusercontent.com/49036494/119996530-87136080-bfd7-11eb-9492-5996676dafb0.png)


6.1 	Terminal Flow (TF)

6.1.1 Subfeatures to be tested
6.1.1.1	Terminal (TF.T)
Terminal users need to check their order to complete them and mark it as a completed.


6.1.2 Test Cases
Here list all the related test cases for this feature

TC ID	Requirements	Priority	Scenario Description
TF.T 00	3.3	H	Display the order with an time order. (New First)
TF.T 01	3.3	H	Mark order as completed once its done.
			
			
![612-2](https://user-images.githubusercontent.com/49036494/119996533-87136080-bfd7-11eb-9fc3-78999ce53726.png)






7.	Detailed Test Cases
7.1 	LU.R.00
TC_ID	LU.R.00
Purpose	Enter valid required fields
Requirements	0.0
Priority	Medium
Estimated Time Needed	5 Minutes
Dependency	Login User test cases should pass
Setup	A restaurant user should be login.
Procedure		[A01] Go to login page.
		[A02] Enter a valid restaurant user id.
		[A03] Enter the valid password for this user
		[A04] Click on the “Login” button.
		[V01] Observe that the login is successful and the restaurant page appears
				-
Cleanup	Logout
	

![7-1](https://user-images.githubusercontent.com/49036494/119996536-87abf700-bfd7-11eb-8334-490b4faa30a0.png)














7.2 	LU.C.00

TC_ID	LU.C.00
Purpose	Enter a valid client user name and password
Requirements	0.0
Priority	Medium
Estimated Time Needed	5 Minutes
Dependency	Login client test cases should pass
Setup	A aclient user should be login.
Procedure		[A01] Go to login page.
		[A02] Enter a valid client user id.
		[A03] Enter the valid password for this user
		[A04] Click on the “Login” button.
		[V01] Observe that the login is successful and the client page appears
				-
Cleanup	Logout

![7-2](https://user-images.githubusercontent.com/49036494/119996538-87abf700-bfd7-11eb-980d-7d4cfc20347a.png)



















7.3 LU.C.01






TC_ID	LU.C.01
Purpose	Enter a valid client name and blank
Requirements	0.0
Priority	Medium
Estimated Time Needed	5 Minutes
Dependency	Login Client must pass
Setup	Client should not login
Procedure		[A01] Go to login page.
		[A02] Enter a valid client user id.
		[A03] Enter the valid password for this client
		[A04] Click on the “Login” button.
		[V01] Observe that the login is not successfull and the login page appears
				-
Cleanup	Logout

![7-3png](https://user-images.githubusercontent.com/49036494/119996540-88448d80-bfd7-11eb-863a-194b42445ac3.png)












7.4 RU.R.00




TC_ID	RU.R.00
Purpose	Add a restaurant user who is not already in db
Requirements	1.1
Priority	Medium
Estimated Time Needed	5 Minutes
Dependency	Add restaurant user must completed
Setup	A restaurant user should be created.
Procedure		[A01] Go to register page.
		[A02] Enter a valid restaurant user name.
		[A03] Enter the valid password for this user
		[A04] Click on the “Register” button.
		[V01] Observe that the login is successful and the admin page appears
				-
Cleanup	Logout


![7-4](https://user-images.githubusercontent.com/49036494/119996542-88448d80-bfd7-11eb-9ecd-c2d45f1e28c7.png)













7.5 RU.R.01








TC_ID	RU.R.01
Purpose	Add a restaurant user who already exist
Requirements	1.1
Priority	Medium
Estimated Time Needed	5 Minutes
Dependency	Register User test cases should pass
Setup	A restaurant should not be created.
Procedure		[A01] Go to register page.
		[A02] Enter a valid admin user id.
		[A03] Enter the valid password for this user
		[A04] Click on the “Register” button.
		[V01] Observe that the register is not successful.
		-
Cleanup	Logout


![7-5](https://user-images.githubusercontent.com/49036494/119996546-88448d80-bfd7-11eb-9712-058fa41c1c04.png)










7.6 RU.C.02







TC_ID	RU.C.02
Purpose	Add a client user who is not already in db
Requirements	1.1
Priority	Medium
Estimated Time Needed	5 Minutes
Dependency	Add User test cases should pass
Setup	An user should be created.
Procedure		[A01] Go to register page.
		[A02] Enter a valid user name.
		[A03] Enter the valid password for this user
		[A04] Click on the “Register” button.
		[V01] Observe that the register is successful
				-
Cleanup	Logout


![7-6](https://user-images.githubusercontent.com/49036494/119996547-88dd2400-bfd7-11eb-997a-37456510d31f.png)











7.7 RU.C.03






TC_ID	RU.C.03
Purpose	Add a client user who already exist
Requirements	1.1
Priority	Medium
Estimated Time Needed	5 Minutes
Dependency	Register User test cases should pass
Setup	An user should not  be created.
Procedure		[A01] Go to register page.
		[A02] Enter a valid client user name.
		[A03] Enter the valid password for this user
		[A04] Click on the “Register” button.
		[V01] Observe that the register is successful.
				-
Cleanup	Logout

![7-7png](https://user-images.githubusercontent.com/49036494/119996548-88dd2400-bfd7-11eb-9fb5-601d4b3ac964.png)












7.8 ODR.C 00






TC_ID	ODR.C 00
Purpose	Scan the qr code
Requirements	2.2
Priority	High.
Estimated Time Needed	1 Minutes
Dependency	-
Setup	QR should be scanned
Procedure		[A01] Go to scan page.
		[A02] Scan the qr code
		[A03] Display the right restaurant


			-
Cleanup	Logout


![7-8](https://user-images.githubusercontent.com/49036494/119996550-8975ba80-bfd7-11eb-9a9b-a227edca86bd.png)









7.9 ODR.C 01







TC_ID	ODR.C 01
Purpose	Display the menu of the scanned restaurant
Requirements	2.2
Priority	High.
Estimated Time Needed	1 Minutes
Dependency	Scan should pass
Setup	Menus displayed
Procedure		[A01] Successfully display menus
				-
Cleanup	Logout


![7-9](https://user-images.githubusercontent.com/49036494/119996551-8975ba80-bfd7-11eb-9c8a-5530c5871114.png)












7.9.0 ODR.C 02








TC_ID	ODR.C 02
Purpose	Customize the order
Requirements	2.2
Priority	Medium
Estimated Time Needed	2 Minutes
Dependency	Scan should pass
Setup	Order completed
Procedure		[A01] Add customization to order
				-
Cleanup	Logout


![7-9-2](https://user-images.githubusercontent.com/49036494/119996552-8a0e5100-bfd7-11eb-989d-c5409f101e29.png)

















7.9.1 TF.T 00





TC_ID	TF.T 00
Purpose	Display the order with an time order (New First)
Requirements	3.3
Priority	High.
Estimated Time Needed	10 Minutes
Dependency	Login Restaurant should pass
Setup	Orders should be displayed
Procedure		[A01] Display the orders
				-
Cleanup	Logout


![7-9-3](https://user-images.githubusercontent.com/49036494/119996568-8d094180-bfd7-11eb-80b3-e0f2e7fa6363.png)











7.9.2 TF.T 01





TC_ID	TF.T 01
Purpose	Mark order as completed once its done
Requirements	3.3
Priority	High.
Estimated Time Needed	15 Minutes
Dependency	Register restaurant should pass
Setup	Notification should be sent
Procedure		[A01] Send notification to client device
				-
Cleanup	Logout

![7-9-4](https://user-images.githubusercontent.com/49036494/119996572-8d094180-bfd7-11eb-84e8-033c515045c0.png)
