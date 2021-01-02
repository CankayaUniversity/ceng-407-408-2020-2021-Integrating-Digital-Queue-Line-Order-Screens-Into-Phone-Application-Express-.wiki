https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Integrating-Digital-Queue-Line-Order-Screens-Into-Phone-Application-Express-/blob/main/SRS.docx


![SRS 001](https://user-images.githubusercontent.com/49036494/103459638-e66b8e00-4d21-11eb-9f7f-e6d0718433e9.png)
                                


SOFTWARE REQUIREMENTS SPECIFICATION

- Nadir Suhan İLTER 201611029
- Can OZAL 201611043
- Muhammed Talha ZAMBAK 201611043



Integrating Digital Queue Line Order Screens Into Phone Application (Express)





SEGMENTS OF CONTENTS

1.0	INTRODUCTION

1.1	What is Express?

1.2	Scope

1.3	Glossary

1.4	Overview of Document


2.0	OVERALL DESCRIPTION

2.1	Product Perspective

2.2.	Devolopment Methodology

2.3	User Characteristic


3.0	REQUIREMENT SPECIFICATIONS

3.1	External Interface Specifications

3.2	Functional Requirements

`	`3.2.1	Profile Management Use Case

`	`3.2.2	User Use Case

`	`3.2.3	Admin Use Case 

3.3	Performance Requirements

3.4	Software System Attributes

`	`3.4.1	Reliability

`	`3.4.2	Availability

`	`3.4.3	Security

`	`3.4.4	Maintainability

`	`3.4.5	Ease Of Use











1. INTRODUCTION

1. What is Express?


`	`This project is will available on both mobile application systems which is IOS and Android. It will be also available as Web Application for terminal
usage which targeted other side of users. The main purpose of project is to reduce the time needed for giving an order from queue to restaurants and
eliminating any possible health risks which can spread by interaction with people and restaurant menus which like COVID-19, Influenza, Sars etc.


`	`Technology of QR will be allow us to reach that goal by simply scanning qr code on the designated areas such as restaurant tables or anywhere close to
the restaurant which user wants to order from. It will also help to restaurants side as reducing time for taking orders and reducing resources by using menus etc. 

`	`This project also can get implement for places which has high queue on it like hospitals, banks for make users relax by simply allow them to
track their current line in queue and notify them when their turn comes.



1.2 	Scope


`	`This project has two side to use which is customer and terminal side. Customer side will be available on both IOS and Android side.	 Anyone wants to use that service will be available to easily download the app from App Store and Google Play without paying any price. On the other side, terminal will be written with different technology to service any information that they need by making available them to track their order queue easily. Terminal side will be available as a website which will make it usable from any device that has consistent network connection. This can be a computer, television, phones and even smart weareable technology. These things make our product 

easy to get and easy to use for potential 2 billion user around the world. 

![SRS 002](https://user-images.githubusercontent.com/49036494/103459639-e7042480-4d21-11eb-9a32-6a15309a91f7.png)

















1.3 Glossary



`	`QR (Quick Response): QR code found on 1994 in Japan. It is a tecnhology that enable us to scan barcode like thinks to get information. It has own language to embed string to itself with some helpful points like allignment. It automatically desing itself as your string message itself. The application for scanning that kind of barcode went white and black to locate it. Machine figure it out with loaded language about code and display, search link or download things from worldwide. It is pretty easy to use on user side and it is really fast thanks to processor performance and it is pretty healty because it does not require any physical touch to another things that scanner does can. Barcodes looks like example here below.



![SRS 003](https://user-images.githubusercontent.com/49036494/103459640-e7042480-4d21-11eb-8bdb-b58b586e32c5.png)


















`	`Database:  Database is a collections of datas which proccess them into a memory to use it later. It has vital role to make things happen in IT. It is actually works together with server to display or get vital information from user to user which is needed to move further for application itself.

There are many things to hold data on databases which can be designed as you wish for your usage. Sometimes maybe you need to store them to reach faster but sometimes maybe you need to hold them more complex to make things more ordinary. As you can use already created databases, you can actually create your own database as you require.



![SRS 004](https://user-images.githubusercontent.com/49036494/103459641-e79cbb00-4d21-11eb-8843-c0aa1a1ced46.png)


















`	`Server:	Server is a thing to make available communication between services or devices. Generally

they communicate between database and application itself to take data from database to load it for application or the other way around. They also connect for world wide web to establish connection for ethernet also.


![SRS 005](https://user-images.githubusercontent.com/49036494/103459643-e79cbb00-4d21-11eb-9351-4b84bf8b1bb3.png)


















Application (APP):	  Application for short term means app 

is a program that we load into our devices to run for specific things to complete. These are the last part of proccess which directly have communication with user. They have user interface and run specific algorithms to complete tasks.

![SRS 006](https://user-images.githubusercontent.com/49036494/103459644-e8cde800-4d21-11eb-8321-95299dacfd33.png)


1.4	Overview Of Document

`	`Remaining segments will give inform about all the aspects due to software requirements and reflections.With all the calculated aspects of usage, there will be explanation for every single of them to explain our product better and simplier. There will be a diagrams and sub-segments to divide subject to sub-elements for better experience.


\2. OVERALL DESCRIPTION 

`	`2.1 Product Perspective 

`	`The main purpose of project is to reduce the time needed for giving an order from queue to restaurants and eliminating any possible health risks which can spread by interaction with people and restaurant menus which like COVID-19, Influenza, Sars etc. 

`	`The project was divided into two important parts: ordering food part and social media part. In food ordering part, thanks to the qr feature of our application on their phones, they can access the menus of the restaurants by reading the qr code. The qr code that the user will read can be on the table in the restaurant or it can be in a place determined by the restaurant. After the user has finished her meal, they will be able to rate the restaurant on different criteria. This will be a preliminary idea for the user who wants to go to this next restaurant. In social media part, users will be able to comment on restaurants or meals or share photos. They will be able to follow each other. Users will be able to see the shares of the users they follow on the main screen. According to the friends, users follow, users may come across a restaurant or meal suggestion.

2.2 Development Methodology 

`	`We decided to use the Rapid Application Development (RAD) method in the project. The reason we chose this method is that we, as a software developer, also put ourselves in the customer position. After the work we do, we constantly ask about the work we do with our group friends and get feedback. Since we will examine the code we write at every stage of the code we write, we will greatly reduce the security risk in the code. We can change places that we don't like and thus we try to make the best product we can.


![SRS 007](https://user-images.githubusercontent.com/49036494/103459645-e9ff1500-4d21-11eb-8f1f-23dc6bbb201b.jpeg)



2.3 User Characteristic

2.3.1.1  Customers

2.3.1.2  Customers must have a consistent network       connection,

2.2.1.3  Customers must have credit cards to order,

2.2.1.4  Customers must be in places where they can read the qr code on the phone.

2.3.2.1  Restaurants;

2.3.2.2  The restaurant should have a place to serve its customers,

2.3.2.3  The restaurant must deliver their promised meals on time,

2.3.2.4  Restaurant must put QR code their own place or other places for customers can read on the phone.


3.0	REQUIREMENTS SPECIFICATION 

3.1 	External User Interface Needs 

3.1.1  User general UIX Needs

UIX will be available and run with an android or ios operating system. 

3.1.2  Hardware interfaces 

Since we will use react native in our application, we planned that our application run on target IOS 10.0 and Android 4.1 or newer versions on it. It depends on which component we will use in the project.

3.1.3  Software UIX for Users

There are no need for extra external UIX usage for users.

3.1.4  Comm. UIX

Again, there are no need for external UIX usage for any kind of users.

**3.2 FUNCTIONAL PROJECT NEEDS**	

3.2.1 Profile Management User Case

Use Case:

`	`1) Login to our service

`	`2) Sign Up to our service

`	`3) Validation of your usage

`	`4) Exit from application

Diagram:

![SRS 008](https://user-images.githubusercontent.com/49036494/103459646-e9ff1500-4d21-11eb-8ab7-a94d9c9b056d.png)

FIGURE I -Profile Management User Case

Description:

This is an explanation for user and our system how will response to new come user or already logged in user in case user want to login, sign up or exit from the application. In case validation required user need validation for using our service.

Step Explanation

1. Admin and the users must be login.
   1. If username and password is invalid that should relogging.
1. Admin and the users can exit from the system.

3.2.2 User Use Case

Using Case:

1) Menu
1) Reservation
1) Comments
1) Order
1) Most Preferred
1) Add Order
1) Show
1) Add
1) Delete
1) Confirmed












Diagram:

![SRS 009](https://user-images.githubusercontent.com/49036494/103459648-e9ff1500-4d21-11eb-84b7-14e3245e19eb.png)

FIGURE II – User Use Case

Description:

` 	`This FIGURE II shows user use case. This defines types of which action the user can perform on the system. The user is also able to use the following functions : Add to Order, Show, Add, Confirmed, Delete with this functions the users can see the most preferred list or see the menu and add to users order or delete and also sees the comments and make reservation on the restaurants.

Initial Step by Step Description:

1. If the users select Menu, the system will show the list of menus in the restaurant and the users can add some think to the users order from menu.
1. If the users select Reservation, the system will show the restaurants vacant places and times and the users can make a reservation with add function.
1. If the users select Comments the suers can comment the filling of the restaurant.
1. If the users select Order the users make an order with add or delete the order and confirmed it here.
1. If the users select Most Preferred the user will see which products more preferred.

3.2.3 Admin Use Case

Use Case:

1) Add
1) Delete
1) Change
1) Confirm
1) Show
1) Answer Comments
1) Menu
1) Reservation
1) Comments
1) Order
1) Most Preferred















Diagram:

![SRS 010](https://user-images.githubusercontent.com/49036494/103459637-e5d2f780-4d21-11eb-95a6-435a2d18277b.png)

FIGURE III – Admin Use Case




Description:

This FIGURE III shows admin use case. This diagram that explains admins privileges. 

Initial Step by Step Description:

1) Admin can add and delete or change the menu in the system.
1) Admin can see the reservation on the system and change, delete and confirm in the system.
1) Admin can see the comments and answer the comments.
1) Admin can view the order and confirm.
1) Admin can change or add to the most preferred list.

**3.3 PERFORMANCE REQUIREMENTS**

1) Processors: Any device that can open a web browser from pc or mobile.
1) Disk space: 99,9 MB.
1) Operating systems: Linux, MacOS, Windows 7, Android or IOS.

**3.4 SOFTWARE SYSTEM ATTRIBUTES**

3.4.1 Reliability

`	`Each user who signs in the system information will be saved in our database and not shared with only one.

3.4.2 Availability

`	`System will work on all operating system.

3.4.3 Security

`	`Before receiving the data from the user, indicated that will only be used for system.

3.4.4 Maintainability

`	`Thest usage files of application will be updated on reliable time periods to be sure everything is on the way.

3.4.5 Ease of Use

`	`We target for easy and fast use for our users. Since we aimed for that, we need to desing our app to work for these things.





