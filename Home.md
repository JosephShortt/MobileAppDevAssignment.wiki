# Welcome to the MobileAppDevAssignment wiki!

## Introduction:
The TravelBuddy app provides users with the ability to explore different countries utilising api technology. It also enables users to keep journal logs of their trips and also to plan trips by entering in details of their stay. 
The goal of this app is to provide users with extensive reach to plan and organise their trips abroad!

## Requirements
* Ionic 7 or above
* node.js
* capacitor/geolocation

## User Guide
Main features:
1.  Destination Search: Users can use the search function to search for any country they want. This allows them to view multiple different pieces of information about their chosen location including the following:
  * Country flag
  * Country capital
  * Main language spoken
  * Currency
  * Country Population
  * Get flights/directions to chosen countries capital by using capacitor/geolocation 
  * Current live weather conditions
  * Country Landmarks with quality images

2. Travel Journal: User's can utilise the the journal function in travelbuddy to log journal entries of their days abroad. User enter's firstly the country they are in along with the date and journal entry and can submit it to be viewed thereafter.

3. Book Holiday: User's can use the book holiday feature to search up flight and accommodation packages on popular irish website loveholidays.ie. The user enters in the details including:
  * Destination - As loveholidays has non disclosed ids for each location. I had to manually search 15 countries through text and grabbed the specific 
    destination id for each country in the url. I can then use these ids in a drop down menu along with all the other details entered by the user as 
    described below to construct the url and redirect the user to loveholidays site.
  * Travel Date(date of departure)
  * Duration(nights)
  * Number of rooms
  * Number of persons staying at accommodation
The user can then search for holiday bundles with their provided info.

## Navigation
The App's navigation is pretty intuitive and allows the user to fluidly traverse between pages.

## Api's
Below is a list of the api's used in my app.
1. https://restcountries.com
2. https://unsplash.com
3. https://www.visualcrossing.com/weather-data
4. Google maps api - to fetch directions from user location to country destination(capital)
