# TEST PLAN RESULTS

•	Nadir Suhan İLTER 201611029
•	Can OZAL 201611043
•	Muhammed Talha ZAMBAK 201611043



Integrating Digital Queue Line Order Screens Into Phone Application (Express)







## LU (LOGIN USER)
* LU.R. 0.0	Enter valid required fields	PASS
* LU.C 0.0	Enter a valid user name and password	PASS
* LU.C 0.1	Enter a valid user name and blank password	PASS

![LU](https://user-images.githubusercontent.com/49036494/120014835-373e9480-bfeb-11eb-9d64-d8ef656077dd.png)










## RU (REGISTER USER)

* RU. R. 0.0	Add a restaurant user who is not already in db	PASS
* RU. R. 0.1	Add a restaurant user who already exit	PASS
* RU. C. 0.2	Add a client user who is not already in db	PASS
* RU. C. 0.3	Add a client user who already exist	PASS

![RU](https://user-images.githubusercontent.com/49036494/120014839-386fc180-bfeb-11eb-8b72-3a7ac9ca727c.png)




## ODR (ORDER)

* ODR. C. 0.0	Scan the QR code	PASS
* ODR. C. 0.1	Display the menu of the scanned restaurant 	PASS
* ODR. C. 0.2	Customize the order	FAIL (Deprecated)

![ODR](https://user-images.githubusercontent.com/49036494/120014842-386fc180-bfeb-11eb-8bbe-3c04f5a537fe.png)












## TF (TERMINAL FLOW)
* TF. T. 0.0	Display the order with an time order	PASS
* TF. T. 0.1	Mark order as completed once its done	PASS

![TF](https://user-images.githubusercontent.com/49036494/120014845-39085800-bfeb-11eb-8672-9da17ceffb53.png)



