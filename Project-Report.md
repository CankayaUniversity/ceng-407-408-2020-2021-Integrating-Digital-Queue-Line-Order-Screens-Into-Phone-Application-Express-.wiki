Download Word File Here: [Report.docx](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Integrating-Digital-Queue-Line-Order-Screens-Into-Phone-Application-Express-/files/5765007/Report.docx)


![Report - Copy 001](https://user-images.githubusercontent.com/49036494/103540226-79373480-4eaa-11eb-9908-33f677da428f.png)

![Report - Copy 003](https://user-images.githubusercontent.com/49036494/103540231-79cfcb00-4eaa-11eb-94b4-68e5690d6c78.jpeg)

Department of Computer Science & Engineering


EXPRESS DIGITAL QUEUE SYSTEM

PROJECT REPORT

Nadir Suhan ILTER – c1611029

Can OZAL  – c1611043

Muhammed Talha ZAMBAK – c1611068




*Version: 1.0*

CONTENTS LIST

1.0:	Abstract

`	`1.1:	Introduction

2.0:	Literature Review

`	`2.1:	Perspective of Usage

`		`2.1.1:  Real World Examples 

`	`2.2:	Market Research

`	`2.3:	Comparision With Current Technologies





3.0:	Software Requirement Specification

`	`3.1:	Overall

`		`3.1.1:  Scope

`		`3.1.2:  Glossary

`		`3.1.3:  Overview of Document



`	`3.2:	Overall Description

`		`3.2.1:  Product Perspective

`		`3.2.2:  Development Description

`		`3.2.3:  User Characteristic

`	`3.3:	Requirement Specifications

`		`3.3.1:  External Interface Specifications

`		`3.3.2:  Functional Requirements

`			`3.3.3:  Profile Management Use Case

`			`3.3.4:  User Use Case

`			`3.3.5:  Admin Use Case



`	`3.4:  Performance Requirements



`	`3.5:	Software System Attributes

`		`3.5.1:  Overall

`			`3.5.1.1:  Reliability

`			`3.5.1.2:  Availability

`			`3.5.1.3:  Security

`			`3.5.1.4:  Maintability

`			`3.5.1.5:  Ease of Use


4.0:	Software Design Document

`	`4.1: Overall

`		`4.1.1:  Purpose

`		`4.1.2:  Scope

`		`4.1.3:  Glossary

`		`4.1.4:  Overview of Document

`	`4.2:  Design Considerations

`			`4.2.1:  Application Desing Approach

`				`4.2.1.1:  Class Diagram

`				`4.2.1.2:  View and Edit the Profile

`				`4.2.1.3:  Make Reservation

`				`4.2.1.4:  Cancel Reservation

`				`4.2.1.5:  Admin Add, Delete, Update 

`						  `Library



`		`4.3:  Use Case

`			`4.3.1:  UI Design

`			`4.3.2:  Database Desing	

`			`4.3.3:  Terminal

`			`4.3.4   Server

`		`4.4:  Enviroment

`			`4.4.1:  Modeling Enviroment



5.0: 	References




















**1.0**

***Abstract***

`	`*This project finds solutions for a problem which consumes the most valuable thing from humanity. Time. We aimed for the problem’s root and developed solution which satisfies all the parameters due to aspects of situation. The problem is time is taken by waiting in a line. This project will digitalize all the queue information into your smart phones which dramatically reduce the time taken by waiting in a line. It will start from restaurant’s queues then will be implemented to hospitals, banks, libraries and so on everywhere where you basically wait in a line for giving back humans precious time by also providing such an other things which every business owner wants like making able them to proceed faster and ability to reduce their resource usage.*















1. **INTRODUCTION**

`	`This project is will available on both mobile application systems which is IOS and Android. It will be also available as Web Application for terminal
usage which targeted other side of users. The main purpose of project is to reduce the time needed for giving an order from queue to restaurants and
eliminating any possible health risks which can spread by interaction with people and restaurant menus which like COVID-19, Influenza, Sars etc.
Technology of QR will be allow us to reach that goal by simply scanning QR code on the designated areas such as restaurant tables or anywhere close to
the restaurant which user wants to order from. It will also help to restaurants side as reducing time for taking orders and reducing resources by using
menus etc. This project also can get implement for places which has high queue on it like hospitals, banks for make users relax by simply allow them to track their current line in queue and notify them when their turn comes.







**2.0	LITERATURE REVIEW**

`	`**2.0.1  PERSPECTIVE OF USAGE**

`		`Even we thinking of doing different implementation to our 		project in the future we will develop the project for restaurants for the 	scope of this course.

`		`In our project, customers can order in two different ways. These 	are order food from the table or away from the restaurant.


`	`**2.1.1 REAL WORLD EXAMPLES**

`	        `Firstly, the customer can order food from the middle-short   	distance by phone with QR code. The important parameters here 	are the food menu, table number and the time you want to buy the 	meal. After 	ordering the meal, the customer can take care of the 	business that needs to be dealt with. Afterwards, he can eat his meal at 	the chosen 	time and at the table number without waiting in line.

`		`On the second way, customers can order their food using the qr 	code 	on the table. Thus, the customer does not have to touch the 	restaurant 	menus. According to the researches, it has been seen that 	the food menus are dirty even from the public toilets. Thanks to our 	application, customers can eat in a healthier environment.

`		`In our application, customers will be able to point and comment 	on the place or meal on various parameters. Thus, customers who 	want to order food can order food by reviewing comments	and ratings. 		In addition, it will be garented that people cannot fake comments 	because customers order food with the QR code.

`		`Our application will be in some kind of social media. People will 	be able to photograph and share the restaurants and dishes they go 	to. They will be able to like and comment on these photographs. 	They 	will be able to follow each other and see which restaurant they go to.

`		`With the suggestion system we will make, we present the 	customers 	with high-rated restaurants related to the food that the 	customer likes or the restaurants that your friends love. Thus, the 	customer can discover new restaurants they can love.

`		`Customers will be notified when the meal is ready in our 	application. Thus, there will be no food queues. In addition, the 	company does not have to employ extra people to receive orders, as 	customers will make their orders over the phone. It can shift the 	existing workforce elsewhere. Especially in touristic places, foreign 	customers and businesses may not be understood due to the 	language barrier. Thanks to our application, customers can order 	without feeling urge to communicate via speaking.

`		`Some of the places where we want to implement the application 	are banks and hospitals. Our aim in hospitals is to notify patients when 	it is their turn, rather than waiting at the doctor's door. This will reduce 	the risk of disease spreading and crowding in the hospital corridors.

`		`Our goal in the bank is to inform the customer by phone 	notification 	when people are in their turn, rather than waiting in line in 	the bank.


**2.2	MARKET RESEARCH**

`	`The invention of new forms of information technology through the smart phone apps has given the hoteliers, banks, hotels, and restaurant to enrich their elements of marketing apparatuses.

`	`Online ordering and delivery platforms have the most powerful force int business today. They maximalism and convenience two cardinal facets of millennial life. For example, with the new technology penetration the peoples in the word using phones and ordering instead of dining out. Therefore, they make this prediction in the market and use these app, we are making an app that will see the gaps in this market and reduce the costs with a better quality, so if we look at the other apps on the market.

`	`Let us look at the most used and preferred apps it today if we look at the first application system name by Restolabs this application has a specifically design this is online portal to cater to small and medium establishment. This application can also be used for pos also at same time so in online orders directly to existing POS, this application is also enabling social media ordering used for digital marketing tools all under one roof. The application also offers branded in house online ordering systems also with this application you can start selling your food online in less than 30 minutes if you want.

`	`The second one is 9Fold this is reliable and fast brand that is how application advertise themselves. In this application the user can see the delivery times, menus and dedicated dashboard management and they can take feedback from users.

`	`The third one is MenuDrive which has application and website, and the user can have delivery from any website also. And they also fast ordering and reordering options this restaurant ordering system promises more return customers, more orders, and big-ticket sizes.

`	`Another one is ChowNow. This application also easiest and fastest platform to delivery. ChowNow is the biggest name in the industry and the ChowNow is partner of Google this means when the customer using this application can order their website, Facebook etc. 

`	`There is also one name RestroApp this also similar with others with this application it provides like menu management, notifications, and history and admin mobile application.

`	`The other one is Bitte it is preferred in places such as restaurants, cafes, beaches, hotels, bars, and pubs. The customer can use QR code on the tables and the waiters take a warning on he is tablet. It helps you to increase your customer satisfaction and business performance by closely monitoring the service quality with the ability to score the service personnel.




**2.3	COMPARISON WITH CURRENT TECHNOLOGIES**

`	`Know if we need to comparison with this kind of technologies you cannot compare this project with other because our project does not fit well with any of them exactly. If we look at our project part by part, our project will reduce your order time and the time you spend in the restaurant much more, in our project you are not going to wait on foot in line to give an order anymore, our project will make you enable to customize your order easily, and all current technologies targets this. In our project assume you are in a foreign country, it will eliminate the language barrier between you and waiter but in some of current technologies   not all of them. The other good way of our project is you do not have to wait in sight of restaurant after you ordered because it will give you a notification when your order is prepared and if we compare with current technologies some of them have but most of them don’t have this property. In our project we don't want you to touch restaurant menus before you eat something it is also same with some current technologies but in our project u will just use your own mobile to see the menu with help of QR code.

`	`After feedbacks of Express we will be implemented to bank and hospital version of this project because of the same things as do not waste time when taking turns and waiting for doctors etc.












**3.0	SOFTWARE REQUIREMENT SPECIFICATIONS**

`	`**3.1  OVERALL**

`		`**3.1.1. SCOPE**


`	`This project has two side to use which is customer and terminal side. Customer side will be available on both IOS and Android side.	 Anyone wants to use that service will be available to easily download the app from App Store and Google Play without paying any price. On the other side, terminal will be written with different technology to service any information that they need by making available them to track their order queue easily. Terminal side will be available as a website which will make it usable from any device that has consistent network connection. This can be a computer, television, phones and even smart weareable technology. These things make our product 

easy to get and easy to use for potential 2 billion user around the world. 

![Report - Copy 004](https://user-images.githubusercontent.com/49036494/103540233-79cfcb00-4eaa-11eb-8756-fecb684c21cf.png)

















`		`**1.3 GLOSSARY**



QR (Quick Response): QR code found on 1994 in Japan. It is a tecnhology that enable us to scan barcode like thinks to get information. It has own language to embed string to itself with some helpful points like allignment. It automatically desing itself as your string message itself. The application for scanning that kind of barcode went white and black to locate it. Machine figure it out with loaded language about code and display, search link or download things from worldwide. It is pretty easy to use on user side and it is really fast thanks to processor performance and it is pretty healty because it does not require any physical touch to another things that scanner does can. Barcodes looks like example here below.



![Report - Copy 005](https://user-images.githubusercontent.com/49036494/103540234-79cfcb00-4eaa-11eb-9f13-198b9394c4f3.png)


















Database:  Database is a collections of datas which proccess them into a memory to use it later. It has vital role to make things happen in IT. It is actually works together with server to display or get vital information from user to user which is needed to move further for application itself.

There are many things to hold data on databases which can be designed as you wish for your usage. Sometimes maybe you need to store them to reach faster but sometimes maybe you need to hold them more complex to make things more ordinary. As you can use already created databases, you can actually create your own database as you require.



![Report - Copy 006](https://user-images.githubusercontent.com/49036494/103540237-7a686180-4eaa-11eb-9d37-bf6067258d1e.png)


















Server:	Server is a thing to make available communication between services or devices. Generally

they communicate between database and application itself to take data from database to load it for application or the other way around. They also connect for world wide web to establish connection for ethernet also.



![Report - Copy 007](https://user-images.githubusercontent.com/49036494/103540239-7b00f800-4eaa-11eb-99f7-a29c591d8862.png)


















Application (APP):	  Application for short term means app 

is a program that we load into our devices to run for specific things to complete. These are the last part of proccess which directly have communication with user. They have user interface and run specific algorithms to complete tasks.

![Report - Copy 008](https://user-images.githubusercontent.com/49036494/103540240-7b00f800-4eaa-11eb-8850-0a41d245558f.png)


**1.4	OVERVIEW OF DOCUMENT**

`	`Remaining segments will give inform about all the aspects due to software requirements and reflections.With all the calculated aspects of usage, there will be explanation for every single of them to explain our product better and simplier. There will be a diagrams and sub-segments to divide subject to sub-elements for better experience.


`	`**3.2  OVERALL DESCRIPTION**

`		`**3.2.1  PRODUCT PERSPECTIVE** 

`	`The main purpose of project is to reduce the time needed for giving an order from queue to restaurants and eliminating any possible health risks which can spread by interaction with people and restaurant menus which like COVID-19, Influenza, Sars etc. 

`	`The project was divided into two important parts: ordering food part and social media part. In food ordering part, thanks to the qr feature of our application on their phones, they can access the menus of the restaurants by reading the qr code. The qr code that the user will read can be on the table in the restaurant or it can be in a place determined by the restaurant. After the user has finished her meal, they will be able to rate the restaurant on different criteria. 

`	`This will be a preliminary idea for the user who wants to go to this next restaurant. In social media part, users will be able to comment on restaurants or meals or share photos. They will be able to follow each other. Users will be able to see the shares of the users they follow on the main screen. According to the friends, users follow, users may come across a restaurant or meal suggestion.

`		`**3.2.2  DEVELOPMENT DESCRIPTION**

`	`We decided to use the Rapid Application Development (RAD) method in the project. The reason we chose this method is that we, as a software developer, also put ourselves in the customer position. After the work we do, we constantly ask about the work we do with our group friends and get feedback. Since we will examine the code we write at every stage of the code we write, we will greatly reduce the security risk in the code. We can change places that we don't like and thus we try to make the best product we can.


![Report - Copy 009](https://user-images.githubusercontent.com/49036494/103540242-7b998e80-4eaa-11eb-9a4c-fd27f6b3a972.jpeg)



**3.2.3 USER CHARACTERISTIC**

**3.2.3.1**  Customers

**3.2.3.2**  Customers must have a consistent   			      network connection,

**3.2.3.3**  Customers must have credit cards to      	  	      order,

**3.2.3.4**  Customers must be in places where they   		      can read the qr code on the phone.

**3.2.3.5**   Restaurants;

**3.2.3.6**   The restaurant should have a place to 		       serve its customers,

**3.2.3.7**   The restaurant must deliver their   	  		       promised meals on time,

**3.2.3.8**  Restaurant must put QR code their own 		       place or other places for customers can 	 	       read on the phone.


**3.3	REQUIREMENTS SPECIFICATION** 

**3.3.1  EXTERNAL INTERFACE SPECIFICATIONS**

**3.3.1.1**  User general UIX Needs

`		`UIX will be available and run with an 				android or ios operating system. 

**3.1.1.2**  Hardware interfaces 

`		`Since we will use react native in our 				application, we planned that our 				application 	run on target IOS 10.0 and 			Android 4.1 or 	newer versions on it. It 		depends on which 	component we 			will use in the project.

**3.1.1.3**  Software UIX for Users

`		`There are no need for extra external UIX 				usage for users.

**3.1.1.4**  Comm. UIX

`		`Again, there are no need for external UIX 			usage for any kind of users.

**3.3.2 FUNCTIONAL REQUIREMENTS**

`	`3.2.1 Profile Management User Case

Use Case:

`	`1) Login to our service

`	`2) Sign Up to our service

`	`3) Validation of your usage

`	`4) Exit from application


![Report - Copy 010](https://user-images.githubusercontent.com/49036494/103540243-7c322500-4eaa-11eb-9b32-b5261ea86b6a.png)

FIGURE I -Profile Management User Case

Description:

This is an explanation for user and our system how will response to new come user or already logged in user in case user want to login, sign up or exit from the application. In case validation required user need validation for using our service.

Step Explanation

1. Admin and the users must be login.
   1. If username and password is invalid that should relogging.
1. Admin and the users can exit from the system.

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











![Report - Copy 011](https://user-images.githubusercontent.com/49036494/103540244-7c322500-4eaa-11eb-97e5-f7ad4132ec9e.png)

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












![Report - Copy 012](https://user-images.githubusercontent.com/49036494/103540245-7ccabb80-4eaa-11eb-8dcc-11f418146d93.png)

FIGURE III – Admin Use Case




Description:

This FIGURE III shows admin use case. This diagram that explains admins privileges. 

Initial Step by Step Description:

1) Admin can add and delete or change the menu in the system.
1) Admin can see the reservation on the system and change, delete and confirm in the system.
1) Admin can see the comments and answer the comments.
1) Admin can view the order and confirm.
1) Admin can change or add to the most preferred list.

**3.4 PERFORMANCE REQUIREMENTS**

1) Processors: Any device that can open a web browser from pc or mobile.
1) Disk space: 99,9 MB.
1) Operating systems: Linux, MacOS, Windows 7, Android or IOS.



**3.5 SOFTWARE SYSTEM ATTRIBUTES**

`	`**3.5.1.1  RELIABILITY**

`		`Each user who signs in the system 	information will 	be saved in our database and 	not shared with only 	one.

`	`**3.5.1.2  AVAILABILITY**

`		`System will work on all operating system.

`	`**3.5.1.3  SECURITY**

`		`Before receiving the data from the user, 	indicated that will only be used for system.

`	`**3.5.1.4  MAINTABILITY**

`		`Thest usage files of application will be 	updated on reliable time periods to be sure 	everything is on the way.

`	`**3.5.1.5  EASE OF USE**

`		`We target for easy and fast use for our users. 	Since we aimed for that, we need to desing our 	app to 	work for these things.

**4.0  SOFTWARE DESIGN DOCUMENT**
**


`		`**4.1  OVERALL**

`			`**4.1.2  PURPOSE**

`	`The purpose of this Software Design Document is providing the details of project titled as “Integrating Digital Queue Line Order Screens into Phone Application Express”.

`	`The target audience is restaurants and café. We aim to minimize the loss of time in restaurants and it enables us to reduce the number of people with whom the customer communicates to almost zero, e.g., waiters.

`	`The purpose of Express project is to reduce the time needed for giving an order from queue to restaurants and eliminating any possible health risks which can spread by interaction with people and restaurant menus which like COVID-19, Influenza, Sars etc. Technology of QR will be allow us to reach that goal by simply scanning QR code on the designated areas such as restaurant tables or anywhere close to the restaurant which user wants to order from. It will also help to restaurant side as reducing time for taking orders and reducing resources by using menus etc. 
















`		`**4.1.2  SCOPE**
**
`	`The Software Design Descriptions will include the general description and features of the project design constraints overall system and data architecture and describes the detailed structure of the components. The Express is an application that aims to minimize the loss of time in restaurants. Express will be accessible as a website which will make it usable from any device that has consistent network connection.


`			`**4.1.3  GLOSSARY**


|SDD|Software Design Description|
| :- | :- |
|SRS|Software Requirements Specification|
|Customers|Customers who want to eat something|
|Admin|Admin who confirming orders|
|QR|QR code for to look menu|




`				`**4.1.4  OVERVIEW OF DOCUMENT**
**
`		`The remaining chapters and their contents are listed below. The remaining segments is the architectural design which explains the development phase and follows as necessary software and hardware architectures and interfaces.











`	`**4.2  DESIGN CONSIDERATIONS**

## `		`4.2.1 APPLICATION DESIGN APPROACH
### `			`4.2.1.1  CLASS DIAGRAM
![Report - Copy 013](https://user-images.githubusercontent.com/49036494/103540247-7ccabb80-4eaa-11eb-9245-43c8ac2a1d01.png)
### `			`4.2.1.2  VIEW AND EDIT THE PROFILE

`	`Users will be able to set their profile pictures, names, dishes they like, from their profiles. Users will be able to set their profile pictures, names of dishes they like from their profiles. They will be able to add a secondary email address. So they can recover their accounts even if they forget the email they signed up for.

After users log in to their accounts, they can see the food their friends ate or the restaurants their friends have gone.


### `		`4.2.1.3  MAKE RESERVATION

`	`After users log in to the system, they can make a reservation from the restaurant. They can choose the time and food they want. If they think they can't reach the meal time, they can delay the meal time. 

`	`With the application we made to make a reservation from the restaurant, you can access the restaurant's menu by scanning the qr code.

`	`In order for them to make a reservation, they should select empty a table and the food they want to eat should be in the restaurant. If these conditions are met, they can make a reservation.

### `		`4.2.1.4  CANCEL RESERVATION

`	`If users want to cancel their reservation, they must cancel their reservations at least half an hour in advance, otherwise no refund will be made.

`	`Users can easily cancel their reservations from the menu in our application.


### `		`4.2.1.5  ADMIN ADD, DELETE, UPGRADE 						LIBRARY
`	`The admin user has the authority to add and delete users and add and delete restaurants. It can use this authority when a member complains or acts improperly.







![Report - Copy 014](https://user-images.githubusercontent.com/49036494/103540223-78060780-4eaa-11eb-8225-65c2699956c7.png)**4.3  USE CASE**

*Express – Flow Chart Diagram*



**4.3.1 UI DESIGN**

`	`UI design is responsible to visualize all the algorithms to the user end side. While doing that it has to be clear and understandable for being easy to use. Since our projects main goal is reducing time on waiting in line, it has to be quick, responsive and pure to eliminate any unneccessary time taken from application. For doing that we are going to keep UI pretty pure and lighting fast. Depending our scheme for UI layers, with a person decent ethernet connection, it will not going to take more than 30 second to give an order or take a line. UI layers will be designed as single layer to connected each other for make things easy to users. 










**4.3.2  DATABASE**

`	`Database will hold all of the information needed for proccess. It will hold user information in its own table to make available logging in, registering etc; with that information, there will be no any other users which has same username or e-mail to prevent harmfull acts. In other table there will be informations for units which can be restaurant menus, banks queue, hospital lines etc. This table will hold all the needed information to digitalize queue lines into our application and unit end terminals. On the terminal table, there will be informations which taken from users and needed to displayed to terminal side which like restaurant workers, bank workers, doctors in hospital etc. Report table will hold any needed information, crash analytics, suggestions, problems, reports to display for us for further updates and devolopments.







**4.3.3  TERMINAL**

`	`Terminal is the web application to display needed information from client to workers like orders, so workers can start to preparing users orders as soon as possible. Web application will be simple to not require any thing except monitor and ethernet connection. It will be easy to use which has only 2 buttons. In order to make thing easy, we do not want to take unneccasary time from workers. With that terminal, it will be really easy to display orders in timeline and give feedback to users whether order is ready or not.


**4.3.4  SERVER**


`	`Server side will run all time process with database information. It will create chain communicate between database, users and workers with their phones and terminals. It will send push notification to user phone to notify them about queue. 






**4.4  ENVIRONMENT**

`	`**4.4.1 MODELLING ENVIROMENT**
**
`	`The environment of Express will be developed by React Native and maybe will contain certain tools from Redux and Hooks. Environment design of Express is containing to all kind of users, so we do not need to adult contents. It can be IOS/Android operating system which can be entered on a phone or on web site.



**5.0  REFERENCES**

1. Pathogen Persistence in Restaurant Menus: Comparison between Materials Martín Gámez N, Mengual Lombar M, Carcedo I, Lopez M.A and Álava J.I.\*

`	`*https://www.longdom.org/open-access/pathogen-persistence-in-	restaurant-menus-comparison-between-materials-jfmsh-1000104.pdf*


1. Alsallaiy, Ibtehal, "BACTERIAL RECOVERY, TRANSFER TO HANDS AND SURVIVAL ON RESTAURANT MENUS" (2013). *All Theses*. 1616.

\*	https://tigerprints.clemson.edu/all\_theses/1616

1. # Survival of Enterococci and Staphylococci on Hospital Fabrics and Plastic (2000) Alice N. Neely and Matthew P.Maley
# `	`https://www.ncbi.nlm.nih.gov/pmc/articles/PMC86187/
#
1. # The European Union summary report on trends and sources of zoonoses, zoonotic agents and food-borne outbreaks in 2013
# https://www.efsa.europa.eu/en/efsajournal/pub/3991
#
1. # Persistence of Salmonella and E. coli on the surface of restaurant menus (2013) Sujata A. Sirsat, Jin-Kyung K. Choi, Barbara A. Almanza and Jack A. Neal
# `	`https://pubmed.ncbi.nlm.nih.gov/23505769/
#
1. # Survival of bacterial pathogens on paper and bacterial retrieval from paper to hands: preliminary results (2011) Nils-Olaf Hübner, Claudia Hübner, Axel Kramer and  Ojan Assadian.
# `	`https://pubmed.ncbi.nlm.nih.gov/22082498/
#
1. # QR Codes: Innovative Technology for Libraries in Electronic Environment (2018) Anil Kumar Jharotia
#
# `	`https://www.researchgate.net/publication/332187538\_QR\_Codes\_Inno	vative\_Technology\_for\_Libraries\_in\_Electronic\_Environment
#
#
1. # A Mobile QR Code Application for an Article: QR-ticle (2020) Esra Eroğlu and Esma Ergüner Özkoç
#
# `	`https://www.researchgate.net/publication/342531476\_A\_Mobile\_QR\_C	ode\_Application\_for\_an\_Article\_QR-ticle
#
#
1. Chang, J. H. (2014). An introduction to using QR codes in scholarly journals.  Science Editing, 1(2), 113-117.   

`	`https://doi.org/10.6087/kcse.2014.1.113 


1. Liu, C., Shi, L., Xu, X., Li, H., Xing, H., Liang, D & Chen, S. (2012). DNA barcode goes two-dimensions: 

DNA QR code web server. PloS one, 7(5), e35146.

https://doi.org/10.1371/journal.pone.0035146


1. Shin, D. H., Jung, J., & Chang, B. H. (2012). The psychology behind QR codes: User experience perspective. 

Computers in Human Behavior, 28(4), 1417-1426. 

https://doi.org/10.1016/j.chb.2012.03.004


1. # SERVICE SPEED AND PATRONAGE OF QUICK-SERVICE RESTAURANTS IN PORT-HARCOURT.
#
# `	`https://www.researchgate.net/publication/317492964\_SERVICE\_SPEE	D\_AND\_PATRONAGE\_OF\_QUICK-	SERVICE\_RESTAURANTS\_IN\_PORT-HARCOURT


1. # The influence of the quality of the physical environment, food, and service on restaurant image, customer perceived value, customer satisfaction, and behavioral intentions (2012) Kisang Ryu, Hye-Rin Lee and Woo Gon Kim
#
# `	`https://www.researchgate.net/publication/235316810\_The\_influence\_o	f\_the\_quality\_of\_the\_physical\_environment\_food\_and\_service\_on\_res	taurant\_image\_customer\_perceived\_value\_customer\_satisfaction\_and	\_behavioral\_intentions


1. # Guest Satisfaction and Restaurant Performance (2007) Sachin Gupta
#
# `	`https://www.researchgate.net/publication/247274257\_Guest\_Satisfacti	on\_and\_Restaurant\_Performance



1. # Customer Restaurant Choice: An Empirical Analysis of Restaurant Types and Eating-out Occasions
# `	`<https://www.researchgate.net/publication/343960966_Customer_Resta>	urant\_Choice\_An\_Empirical\_Analysis\_of\_Restaurant\_Types\_and\_Eatin	g-out\_Occasions



1. Xiang, Z.; Gretzel, U. Role of social media in online travel information search. Tour. Manag. 2010, 31, 179–

`	`188,

`	 `doi:10.1016/j.tourman.2009.02.016. 


1. Ye, Q.; Law, R.; Gu, B. The impact of online user reviews on hotel room sales. Int. J. Hosp. Manag. 2009, 28, 

`	`180–182,

`	 `doi:10.1016/j.ijhm.2008.06.011. 


1. Dellarocas, C. Reputation mechanisms. In Handbook on Information Systems and Economics; Hendershott, T., 

`	`Ed.; Elsevier Publishing: Amsterdam, The Netherlands, 2006; pp. 629–	660. 


1. Dowling, G. Creating Corporate Reputations; Oxford University Press: Oxford, UK, 2001. 


`     `20. Fombrun, C.J. Indices of corporate reputation: An analysis of      	media rankings and social monitors’ 

`	`ratings. Corp. Reput. Rev. 1998, 1, 327–340, 



`	`doi:10.1057/palgrave.crr.1540055. 


21. `        `Foroudi, P. Influence of brand signature, brand awareness, brand 	attitude, brand reputation on hotel industry’s brand performance. Int. J. 	Hosp. Manag. 2019, 76, 271–285, 	

doi:10.1016/j.ijhm.2018.05.016. 


`     `22. Loureiro, S.M.C.; Kastenholz, E. Corporate reputation, satisfaction, 	delight, and loyalty towards rural 

`	`lodging units in Portugal. Int. J. Hosp. Manag. 2011, 30, 575–583, 



`	`doi:10.1016/j.ijhm.2010.10.007. 


`     `23. Su, L.; Swanson, S.R.; Chinchanachokchai, S.; Hsu, M.K.; Chen, X. 	Reputation and intentions: The role of 

`	`satisfaction, identification, and commitment. J. Bus. Res.2016,  69, 	3261–3269, 

`	`doi:10.1016/j.jbusres.2016.02.023. 


`     `24. Chang, K.-C. How reputation creates loyalty in the restaurant 	sector. Int. J. Contemp. Hosp. Manag. 2013, 

`	`25, 536–557, 

`	`doi:10.1108/09596111311322916. 


`     `25. Han, S.H.; Nguyen, B.; Lee, T.J. Consumer-based chain restaurant 	brand equity, brand reputation, and 

`	`brand trust. Int. J. Hosp. Manag. 2015, 50, 84–93,

` 	`doi:10.1016/j.ijhm.2015.06.010.


