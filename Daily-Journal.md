## Day 1

## Health App Project

### Project Setup

Team Name: **JAZE**

### Discussed different ideas and projects to come up with the one we like as a team.

Steps we took on a planning stage:
- We decided on what features our web app needs to have.  
- Added User stories.   
- Decided on Technologies we will use for this project.  
- Draw Entity-relationship diagram. 

### Documenting our learning:
- We agreed on starting using Wiki as our source of knowledge share and reflection.
- Card Wall:
We decided to use GitHub's project board for workflow organization.  

#### Discussed and came up with a plan for **MVP** to be delivered Wednesday evening. 

#### 1st 2-day sprint goals:

- Have input form completed that able to pass input values via props. 
- Have a map that displays users locations and routes selected/passed via the form.

## Day 2

Split into two groups and started working towards completing MVP goals. 

#### How it went:
- Group one (Zsofi & Andrew) tackling **Form element**
  * user can input a postcode or string, and by clicking Generate, the user input is converted to geographic coordinates
  * used a geocoding API to achieve this
- Group two (Ed & Jed) working on **Map** element and ability to display it in DOM 
  * used geolocation to get the user's location on the map
  * used Google Maps API to display the map

#### What we learnt:
  * how to geocode
  * about GeoJSON
  * async await 
  * geolocation API
  * Google Maps' Maps Javascript API

## Day 3

Split into two groups and carried on working to complete the MVP by the end of the day and thus achieve our 2-day sprint goals.

#### Goals for the day: 
- Group 1 (Jed & Andrew): upon filling out the form, the route should be displayed on the map
- Group 2 (Ed & Zsofi): continuous integration, get access to code coverage, improve code coverage by writing more tests

#### How it went: 
- Group 1: used Leaflet & Leaflet routing machine to get the route displayed on the map
- Group 2: 
  * used Istanbul and Cypress plugins to display the code coverage when the tests are run
  * connected the project to Travis. The build is currently failing.
  * wrote more feature tests to improve code coverage

#### What we learnt:
  * Travis setup for Javascript apps
  * code coverage setup for Cypress with Istanbul & Cypress plugins
  * testing server responses
  * how to use Leaflet & Leaflet routing machine

#### 2nd 2-day sprint goals:

- Write missing feature tests 
- Implement a way to select mode of transport
- Get the route displayed properly, without the directions
- Firebase integration (save api keys on backend) and deployment to surge
- Implement feature to select a round trip

## Day 4

As a team we carried out research about implementing a Firebase backend.

#### Goals for the day: 
- Group 1 (Jed & Zsofi): Firebase integration and deployment to surge, implement round trip feature
- Group 2 (Ed & Andrew): improve code coverage by writing more tests, get the route displayed properly without the directions covering too much space

#### How it went: 
- Group 1: 
  * created account and initialised Firebase for our project. Firebase integration is currently on hold due to issue with cloud functions.
  * deployed React app to Surge
  * started implementing the round trip functionality using a different API
- Group 2: 
  * wrote more feature tests
  * route is now displaying correctly with a small directions window - used Graphhopper API

#### What we learnt:
  * initialising Firebase for a project
  * using the Graphhopper API
  * deploying app to Surge
  * navigating around code that was written by someone else

## Day 5

#### Goals for the day: 
- Group 1 (Jed & Zsofi): Implement round trip functionality
- Group 2 (Ed & Andrew): improve code coverage, feature to start start-end trip from user's location, add activity types to start-end trip

#### Extra session:
- Group 1 (Andrew & Jed): make the map component re-render each time it receives props, set up randomisation
- Group 2 (Zsofi & Ed): feature to start roundtrip from user's location, add activity types to roundtrip, re-arrange forms as per mockups

#### How it went: 
  * added 'use my location' button and activity types dropdown to both forms
  * implemented roundtrip 🎉
  * added feature tests

#### What we learnt:
  * manipulate data response from Open Route Services API
  * mockups
  * stop panicking

## Day 6 & extra Saturday

#### Goals for the day: 
* add toggle between 2 forms
* save routes to db
* display routes from db
* show list of saved routes
* delete saved map
* fix edge cases on form
* remove duplicated routes on map
* styling
* randomise functionality
* add continuous integration

#### How it went:
* finally managed to display only one route at the time 🎉
* saving to & reading from & delete from database works
* added styling
* Travis is failing now

#### What we learnt:
* how to work with database queries in Firestore
* how to work with a lot of asynchronous Javascript in Leaflet
* working with Travis & CI
* conditional rendering in React

## Day 7

#### Goals for the day: 
* style cards of saved routes
* automatic refresh upon saving to database & deleting from database
* manipulate route on front end
* show saved routes only created by logged in user
* add navbar
* remove direction boxes except 1
* input box refresh

#### How it went:
goals met

#### What we learnt:
* styling
* props & state in React
* working with Leaflet
* Firestore queries
 
## Day 8

#### Goals for the day: 
* improve code coverage
* show separate 'My Routes' view when user is logged in
* show error messages
* logged in only features
* styling

#### How it went:
* managed to complete most of the goals, improving code coverage is a challenge

#### What we learnt:
* styling, cypress tests, e2e tests, conditional rendering

## Day 9 

#### Goals for the day:
* write & practice presentation
* plan the rest of the tasks
* carry on styling

## Day 10
* demo day presentation 🎉