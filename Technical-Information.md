Welcome to the TokioHotelFanAppWpf wiki!

Author: Michelle Vanwettere
Release Date: December 6th, 2020

**Description and purpose of the application**

This application is created for fans of the band Tokio Hotel so they have one place to go to find all the information they could want on the band.
Users can register and log in and their information is stored in the external database linked to the application. They can also edit their information or delete their profile.

There is a page that contains information on the band and the band members as well as a discography page that shows all of the albums, including information on the release date, copies sold, and record company. Every album also shows a list of songs, which includes information on the songs such as name, writer, and producer. Finally, the discography page also holds a music player than can play the selected songs. Currently, this is only available for the Dream Machine album.


**Technologies and Design Patterns**

This project is created using N-tier design meaning I have used a Data layer, a business layer, and a presentation layer. The business layer contains all of the back-end code, the data layer contains the seed data as well as the connection to the external database and the presentation layer is organized according to the MVVM-model, using views and corresponding view models. 

**External Data Source**

The user information is stored in an external SQL database called tokiohotel.sql. This is linked to the project using the MySql and MySqlConnector packages. I used a WAMP server to connect this. In order to do this, you need to make sure to have a WAMP server installed on your computer. 
This is the link I used: https://sourceforge.net/projects/wampserver/

Once this is installed, make sure to configure the phpmyadmin by going to http://localhost/phpmyadmin and import the database included in the Github repository. Then connect the database to the project using MySqlConnector. 