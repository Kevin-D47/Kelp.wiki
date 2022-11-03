# Welcome to the Kelp!

Kelp is a clone of Yelp that is a crowd-sourced local business review and social networking site. Users can browse business to find what they are looking for along with reviewing those businesses they have visited. Users themselves if they have one also have the option of managing their own businesses on the site.

Link to test out website: https://kelp-app-aa.herokuapp.com/

<br>

## Tech Stack
  Frameworks, Libraries, and Platforms:

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Redux](https://img.shields.io/badge/redux-%23593d88.svg?style=for-the-badge&logo=redux&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)

Database:

![SQL](https://img.shields.io/badge/SQL-07405E?style=for-the-badge&logo=sqlite&logoColor=white)

Hosting:

![Heroku](https://img.shields.io/badge/Heroku-430098?style=for-the-badge&logo=heroku&logoColor=white)

<br>

## How to run Kelp Locally

* Clone/download the repo https://github.com/Kevin-D47/Kelp

* cd into Kelp-main folder and ``` run pipenv install ```

* Open two terminal paths for both Kelp-main and react-app.
* Under Kelp-main run ```pipenv shell``` then ```flask run```, for react-app run ```npm install``` then ```npm start```
* Create a .env file under the root of the backend folder with the following contents:

  ``` REACT_APP_BASE_URL=http://localhost:5000 ```

<br>

## Getting started
Clone the repository then install dependencies

Using ```pipenv install -r requirements.txt ```
Create a .env file based on the example with proper settings for your development environment

Get into your pipenv run ```pipenv shell```, ```flask db migrate```, ```flask db upgrade```, ```flask seed all``` and ```flask run```

<br>

## Environment Info
* On root directory create a .env file and add
```
FLASK_DEBUG=True
SECRET_KEY=«generate_strong_secret_here»
DATABASE_URL=sqlite:///dev.db
```

* Inside react-app create another .env and add
```
    REACT_APP_BASE_URL=http://localhost:5000
```

<br>

## Features To Add

### Images (not yet implemented)
* All users can get all Images for a Business on its details page.
* Logged-in users can post a Image.
* Logged-in users can delete their own Images.
* All users can see how many total Images are on a Business.

### Type (not yet implemented)
* Businesses will have types such as delivery, takeout, or dine-in
* All users will be able to filter or search by business type
* Logged-in users can specify what type of business they are upon creating a new business
* Logged-in users can edit the type of business they own
* Logged-in users can delete the type of business they own

### Menu (not yet implemented)
* Business will have there own menu of food items
* All users will be able to see all menu items for a specific business
* Logged-in users can create menu items for their business
* Logged-in users can edit menu items for their business
* Logged-in users can delete menu items for their business

### Search Bar (not yet implemented)
* All users can utilize the search bar to get/search by Business title, username, and type.
* every time the user inputs letters it will update the Businesses that they're searching for.

### Follow (not yet implemented)
* Logged-in users will be able to follow their favorite businesses.
* Logged-in users can see what businesses they follow on their profile page.

### Maps (not yet implemented)
* Businesses will be able to show their location on Google Maps

<br>

## Challenges
* A challenging part of the project on the backend would be getting the table relationships properly associated with one another.
* A challenging part of the project on the frontend would be getting data to show up properly in tandem with the many different dispatches. 

<br>

## Things to Improve 
* Optimize some of the backend code
* Clean up my CSS and class naming

