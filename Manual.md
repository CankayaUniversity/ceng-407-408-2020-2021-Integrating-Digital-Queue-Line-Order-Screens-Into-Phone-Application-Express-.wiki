

# USER MANUAL 
**Integrating Digital Queue Line Order Screens Into Phone Application (Express)**

•	Nadir Suhan İLTER 201611029

•	Can OZAL 201611043

•	Muhammed Talha ZAMBAK 201611043



## ANDROID APPLICATION



![1](https://user-images.githubusercontent.com/49036494/120015216-c186f880-bfeb-11eb-8751-7c4e7ae5015d.png)

Use your account credientals to login in. If you do not have any account, Press the text of ‘Do not have an account?’ to register.




 
![2](https://user-images.githubusercontent.com/49036494/120015217-c2b82580-bfeb-11eb-8989-423b6a55d2cf.png)

You can register here.

 
![3](https://user-images.githubusercontent.com/49036494/120015220-c3e95280-bfeb-11eb-8eed-16ee79c660be.png)

Top left icon is a profile icon which will show your whole order history from all restaurants that you have ordered. Top right icon will make you log out from your current account. Middle button is where you press when you want to scan the QR code of the restaurant.



 
![4](https://user-images.githubusercontent.com/49036494/120015221-c3e95280-bfeb-11eb-9b69-6bb96f115853.png)

This is inside of a profile, where you can see your history of orders from all restaurants, comment and rate. Also you can repeat your order with pressing repeat icon on the left for each order that you gave.

 
![5](https://user-images.githubusercontent.com/49036494/120015223-c481e900-bfeb-11eb-8c4f-8d43aacc0ac9.png)

This is the screen you see after scanning the QR code. In this example we scanned the code of Burger King in according in this walkthrough. You can see details of your scanned restaurant, press Menu button to display menu of the restaurant or press top right icon to show your history orders from that specific scanned restaurant.
 
![6](https://user-images.githubusercontent.com/49036494/120015226-c51a7f80-bfeb-11eb-937a-1680207cb087.png)

This is the screen of specific restaurant history order, pretty similar with your whole order history screen and yes you can also repeat your order from that screen too.
 
![7](https://user-images.githubusercontent.com/49036494/120015229-c5b31600-bfeb-11eb-9b57-bd4358cf2906.png)

This screen will display the restaurant menu. Each segment is seperated for better customer experince. You can add item by pressing the little plus icon where is placed left side of the each item.
 
![8](https://user-images.githubusercontent.com/49036494/120015230-c64bac80-bfeb-11eb-9eac-9a7b04448084.png)

You will see this after you click the item that you want to add your basket where you can decide the quantity of an order. Decide it, then press big green button to add it into your basket.


 
![9](https://user-images.githubusercontent.com/49036494/120015232-c6e44300-bfeb-11eb-811d-36988880c6c6.png)

This is your basket where all the items displayed. If you want to delete your basket, click the rightmost button, if you want to proceed click green button to give an order.
 
![10](https://user-images.githubusercontent.com/49036494/120015234-c6e44300-bfeb-11eb-81a3-c0e7d91e407c.png)

You can see your order has been delivered to restaurant and you can see your orders are being prepared right now.
 

![11](https://user-images.githubusercontent.com/49036494/120015235-c77cd980-bfeb-11eb-9826-3d8bbc37af25.png)

This is the screen of terminal for a specific restaurant. As you can see, our order has been delivered to restaurant. After they complete the order, they will press okay button.
 
![12](https://user-images.githubusercontent.com/49036494/120015236-c8157000-bfeb-11eb-9614-97b476c2e2ca.png)

Once our order has been completed by restaurant, notification will pop up with a specific name of an order to inform us.

 
![13](https://user-images.githubusercontent.com/49036494/120015237-c8ae0680-bfeb-11eb-9c1a-7802424fa58f.png)

If you turn back to application, you can see now its say its completed with an orders that displaying ingredients on it. Congratulations, you have successfully ordered your first order!







## API

Requirements

•	Node.js
-	Version: Since I use v12.19.0 for node.js I highly recommend using this version or a newer
•	Npm
-	Version: Since I use 7.6.3 for npm I highly recommend using this version or a newer
•	Forever (optional – There are other alternative run this api )
-	Version: Since I use v3.0.4 I highly recommend using this version or a newer

Running Steps
•	Run `npm install` to install the needed libraries
•	Create config/config.env file from root and populate this informations
MONGO_URI=
JWT_SECRET=
JWT_EXPIRE=
JWT_COOKIE_EXPIRE=
•	Run `forever start -w server.js` to start rest api (if you decide to use forever)

Manual of Api: http://104.248.207.133:1234/



## TERMINAL


![1](https://user-images.githubusercontent.com/49036494/120016129-e4fe7300-bfec-11eb-8cd3-9acc6713860d.png)

First of all, you need to Login if you have account but if you don’t have account you can sign up and create restaurant.


![2](https://user-images.githubusercontent.com/49036494/120016132-e4fe7300-bfec-11eb-87b6-c8c0a9bfc9f4.png) 

It is very easy to sign up you need to write your name and creating a password and the e-mail address you use.



![3](https://user-images.githubusercontent.com/49036494/120016135-e5970980-bfec-11eb-8cf4-1b3f0e08a1ad.png)

After you login or sign up you can easily create a restaurant by entering the restaurant’s name, description, website, phone number, address and email address.




 
![4](https://user-images.githubusercontent.com/49036494/120016136-e5970980-bfec-11eb-8005-0c8021878a3f.png)

Or if you have already a restaurant you can list the whole restaurant’s you have got by list of restaurants tab. In this tab, you can see all your restaurants and at the same time update or delete the information of those restaurants. In this tab, you can also be directed to the pages where you can view the menus of the restaurants or add a menu. You can also go to the order section from here.



 
![5](https://user-images.githubusercontent.com/49036494/120016137-e62fa000-bfec-11eb-866f-9af0f75f55aa.png)

If you press to Menu Ekleme button you can easily create it by entering the menu name, description, and type of the menu.



![6](https://user-images.githubusercontent.com/49036494/120016140-e62fa000-bfec-11eb-9859-af5e5d656b7a.png)

If you press to Order List button you can see the coming orders and preparing orders in here in chosen restaurant and if it is done you can press to onayla button and make the customer notify.

 
![7](https://user-images.githubusercontent.com/49036494/120016141-e6c83680-bfec-11eb-9f48-86a76af647f9.png)

If you press to Menu List button you can go to list of menus in this page, you will see all menus of the chosen restaurants. And at the same time update or delete the information of those menus. In this tab, you can also be directed to the pages where you can view the menu items of the menu or add a menu item. 

 
![8](https://user-images.githubusercontent.com/49036494/120016128-e465dc80-bfec-11eb-8f04-101803710f3a.png)

If you press to MenuItemList button and go to list of menu items in this page, you will see all menu items of the chosen menus and at the same time update or delete the information of those menu items.
 

If you press to MenuItemEkleme button and go to create a new menu item you can easily create it by entering the menu item name, description, type and price of the menu item.
