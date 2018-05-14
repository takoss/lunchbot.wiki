# May 16, 2018
## Activity rundown
* [**UI&UX AB Tests**](https://github.com/karniol/lunchbot/wiki/UI&UX-AB-Tests)
#### Charlie
- Created user interface for displaying vegetarian menu items 
- Added internationalization support for the user interface
- Front-end bug fixes and other small improvements
- Refactored for scalability
#### Tanel
- Added parsing for vegetarian menu items
- REST endpoints for different locales
- Parser bug fixes
- Refactored for scalability
- Unit testing

## Burndown Graph
![Burndown Graph](https://i.imgur.com/re1kvqi.png)

# April 10, 2018

## Activity rundown
#### Charlie: front-end ninja
- Re-designed mobile app with Bootstrap
- Created price filtering interface
- Created FoodService details view within Menu view
- Improved navigation and routing within the app
- Wrote unit tests for menu parser strategies
- Refactored code: back-end and front-end
- Improved menu parsing strategies

#### Tanel: back-end samurai
- Improved and documented database design
- Created price filtering server-side functionality
- Added parser for Rahva Toit
- Added and documented REST endpoints
- Created opening times back end functionality
- Wrote unit tests for Spring and menu parser strategies
- Refactored code: back-end

## Third iteration plans
- More FoodServices
- Option to display in English
- Improve details view of FoodService in Menu view
- Rating system and sorting by popularity
- MenuItem tags, e.g. daily offer, vegetarian
- Refactoring, optimizing code for scalability
- More attractive display for browser
- Make it clear that the FoodService is closed for today if it is so
- Bathe in dollars

## Problems
- Document better

## Burndown Graph

![Burndown Graph](https://i.imgur.com/joH3Xzi.png)

_We planned to add the rating functionality during the second iteration. The feature is now planned for the third iteration._


# March 13, 2018

## Retrospective

#### Stop
- Procrastination :-)

#### Start
- Kanban board in Trello
- Divide tasks between the team members
- Use uniform terminology to avoid confusion
- Familiarize all team members with both front- and back-end technologies

#### More
- Teach each other about what we have learned about the used technologies
- Granular tasks and setting deadlines for these tasks
- Write documentation
- Write code comments

#### Less
- Make development less dependent of the progress of another team member

#### Keep
- Keep going


# March 7, 2018

## Second iteration plans
 
* Rename cafe -> food service and cafes -> food services everywhere
* Code refactoring
* Make parsers for the rest of the cafes
* Make different URL-s parse with different parsers
* Front-end pull list of /cafes from server and display their menus.
* Back button to menu view
* Filter menuitems by price
* Make menu colors static
* Redesign & document database tables
* Document REST endpoints
* Ask the cafe companies whether they could keep the filename same.

## Third iteration plans
* Web form for adding - think whether it has a point
* Make clickable link from menu to google maps location
* Rating system

# February 26, 2018

The analysis that has to be done before creating the application is pretty much finished and the parser for some of the restaurants' menus is finished. We have fallen a bit behind schedule on starting development on the application, but we will try to get a working MVP ready by the first deadline.

## Activities up until now
#### Liis
* User stories
* User interface prototyping

#### Charlie
* Repository and wiki setup
* Menu parser development

#### Tanel
* Software stacks setup
* Database setup

## Tasks as user stories

Tasks to complete during the first iteration with assignee, scope and deadline.

**Definition:**  one complexity unit - one hour of work of an experienced programmer who is familiar with the necessary tools.

* As a user, I want to have an easy-to-read overview of the menus of restaurants around university campus, because then it is easier to decide where I want to eat.
  * Create script that parses menu data from restaurant menus.  `Charlie` `5`  `completed`
    * _Only restaurants of Daily's restaurants in the first iteration_
  * Create a database with places and their menus.  `Tanel`  `3`  `01.03`
  * Create script which inserts menu data to the database.  `Charlie`  `2` `05.03`
  * Create back-end functionality for sending the menu of a specific restaurant to front-end. `Tanel`  `3` `05.03`
  * Create front-end which displays appropriate menu data to the user.  `Liis`  `5`  `05.03`

* As a user, I want to browse through different menus easily.
  * Create back-end functionality for sending information about all restaurants to front-end. `Tanel` `2` `03.03`
  * Create a logical navigation system in front-end for switching restaurants.  `Liis`  `3` `03.03`