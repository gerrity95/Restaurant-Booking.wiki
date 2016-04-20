Welcome to the Restaurant-Booking wiki!

Restaurant Reservations

 What will this App do?

This app is for making restaurant reservations easier. It will be based on the users location or a location they specify. We will provide the menu and reviews of the restaurant along with the ability to make a reservation. 

Making a reservation
At the moment this can be quite a tedious process, i.e. ringing up different restaurants to find out they don't have space etc. With this app, you will be able to see what seats the restaurant have at any given time.
The user must:
•	Specify the amount of people
•	Specify the date and time
Returned will be the if there is an available space, and the ability to book it.
	If booking it the user will specify their mobile number & their name
Providing the Menu
This can be done by providing a PDF of the menu or as an actual page.
Reviews
I think the best way to do this is by accessing the trip advisor API, or something in a similar fashion. Not necessary to do this ourselves.

Technology needed
Initially the focus will be on developing this on Android. For that Java and XML will be needed. Python can also be used.
SQL will be needed to contain and access the data. Multiple databases needed, based on:
•	The restaurants: Their menu, reviews and also information about the available tables and the total amount of tables etc.
•	Areas: Databases containing lists and information involving the associated restaurants.
•	From what I have read, SQLite is the method for connecting Android apps and SQL.

Homepage

On this page you will be given a small amount of information about the app. The user will then be asked to either input the location they want to view, or do it based on their current location and a specified radius. 

Location Page

Provided on this page will be a list of all the restaurants. You can specify the type of restaurant you want to view. The information in this list will provide the name of the restaurant, the type of food they provide and also their star rating or equivalent from trip advisor. 

Restaurant Page

Here the user will see a small blurb about the restaurant, their contact details, a link to their menu and also the 'reservation' interface. This interface will ask the user what time and date they want to make the reservation for and also the size of the table they want.
Provide opening times for the restaurant***(Add on)***

How do we make money?
There is two primary ways I see that we can do this. The first is through ads. At the moment I don't know enough about how this works to go into too much detail.
The other way is by letting the restaurants sign up. For instance, we would ask the restaurant to sign up for a fixed fee so that their restaurant can feature on our app. This is a membership style way of making money. This means we will have to include a much larger array of restaurants.

Some interesting Links:

SQL Database Encryption: http://www.boards.ie/vbulletin/showthread.php?t=2057545424
Prototype Developer: http://www.pixate.com/
Developing Android in Python: https://ep2013.europython.eu/conference/talks/developing-android-apps-completely-in-python
Fusion Tables: https://support.google.com/fusiontables/answer/2571232?hl=en



The Restaurants Themselves
I think having an idea of how JustEat.ie works would be good, i.e. how the orders made there get to the individual restaurants. An online web app could be a way for the restaurants to access the reservations made through the app, maybe a notification will appear with details about the reservation. Not sure the best method of approaching this.

What needs to be done
•	What databases needed to be made, their attributes, how they relate etc. diagrams should be developed
•	Investigation regarding a server and all information associated
•	Layout the flow of the app, how the users will use it etc. Identify the core features and also the add on features. Should be done in a diagram
•	Look at the app 'whatsalon', similar idea
•	Research Fusion Tables how they can link up
•	A potential problem is the fact that how will we know what reservations are made in the restaurant not through the app.

Extra Features
This can be added to whenever an idea Is thought of
•	The ability to search individual restaurants
•	The ability to favourite restaurants

Control Flow Diagram: (Both this and database structure are attached)

Database Structure


