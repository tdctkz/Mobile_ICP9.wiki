# Welcome to the Mobile_ICP9 wiki!
## In Class Programming (ICP):
### My Pizza: Pizza ordering app

***
Github Link: [https://github.com/UMKC-APL-WebMobileProgramming/ICP9-tdctkz](https://github.com/UMKC-APL-WebMobileProgramming/ICP9-tdctkz)

***
* This ICP asked to make an application for ordering pizza using the buttons 'order' and 'summary'.

* First I created 3 Empty Activities and each activity consist of files with extensions .java and .xml

* One of the empty activity is used for Main page([MainActivity.java](https://github.com/tdctkz/Mobile_ICP9/blob/main/sources/MyOrder/app/src/main/java/com/example/vijaya/myorder/MainActivity.java), [activity_main.xml](https://github.com/tdctkz/Mobile_ICP9/blob/main/sources/MyOrder/app/src/main/res/layout/activity_main.xml)), order page([order.java](https://github.com/tdctkz/Mobile_ICP9/blob/main/sources/MyOrder/app/src/main/java/com/example/vijaya/myorder/order.java), [activity_order.xml](https://github.com/tdctkz/Mobile_ICP9/blob/main/sources/MyOrder/app/src/main/res/layout/activity_order.xml)) and the last one is used for Summary page([summary.java](https://github.com/tdctkz/Mobile_ICP9/blob/main/sources/MyOrder/app/src/main/java/com/example/vijaya/myorder/summary.java), [activity_summary.xml](https://github.com/tdctkz/Mobile_ICP9/blob/main/sources/MyOrder/app/src/main/res/layout/activity_summary.xml)).

* I started with the activity_main.xml file. In this section, I will define the layout of my application and create the user interface. 

* In all the xml files : In order to display the required fields on the mobile application, I have dragged and dropped customer name, buttons, checkboxes, radio buttons into the layout and constrained them so that all fields will be properly centered.

* Next, the MainActivity.java file is used. This is where majority of the coding will be since this is what users would see upon starting up the app. To create an email function using intents, we must first create the email intent. The code Intent e_intent = new Intent(Intent.ACTION_SEND) will allow you to create an intent with the goal of sending an email. 

## [Sources code](https://github.com/tdctkz/Mobile_ICP9/tree/main/sources/MyOrder)

[MainActivity.java](https://github.com/tdctkz/Mobile_ICP9/blob/main/sources/MyOrder/app/src/main/java/com/example/vijaya/myorder/MainActivity.java)

[order.java](https://github.com/tdctkz/Mobile_ICP9/blob/main/sources/MyOrder/app/src/main/java/com/example/vijaya/myorder/order.java)

[summary.java](https://github.com/tdctkz/Mobile_ICP9/blob/main/sources/MyOrder/app/src/main/java/com/example/vijaya/myorder/summary.java)

[activity_main.xml](https://github.com/tdctkz/Mobile_ICP9/blob/main/sources/MyOrder/app/src/main/res/layout/activity_main.xml)

[activity_order.xml](https://github.com/tdctkz/Mobile_ICP9/blob/main/sources/MyOrder/app/src/main/res/layout/activity_order.xml)

[activity_summary.xml](https://github.com/tdctkz/Mobile_ICP9/blob/main/sources/MyOrder/app/src/main/res/layout/activity_summary.xml)

## [Output](https://github.com/tdctkz/Mobile_ICP9/tree/main/documents)

Main Activity page
![](https://github.com/tdctkz/Mobile_ICP9/blob/main/documents/output1.png)

![](https://github.com/tdctkz/Mobile_ICP9/blob/main/documents/output2.png)

Order summary page
![](https://github.com/tdctkz/Mobile_ICP9/blob/main/documents/output3.png)

![](https://github.com/tdctkz/Mobile_ICP9/blob/main/documents/output5.png)

Send a receipt to customer's email
![](https://github.com/tdctkz/Mobile_ICP9/blob/main/documents/output4.png)

![](https://github.com/tdctkz/Mobile_ICP9/blob/main/documents/output6.png)
