# Material UI

This is the approach used to design the user interface for the project. 

Emphasis that this is still in Minimum Viable Product stage I think it is important not to put too heavy emphasis on the UI design.
It it easy to go overboard in UI design which can risk of convoluting many important design that we want to build at this phase.


## Pages
In order to show the UI there should be pages. In Next.js the JavaScript files inside the pages directory automatically becoming the URL routing path.
This makes the setting up routing simpler.
There are will be 3 pages:
1. index.js
2. dashboard.js
3. book.js

Other than these are supporting elements.

### Dashboard
This is the main initial process on bookeeping:

<img src="images/dashboard.jpg" alt="Dashboard design" />

## Components
Components are views that does not have their own URL. They need page to display them but it gives the desiner to program how they should be displayed.

### Navigation Bar
This is loose definition some will call it App bar or something like that. 

<img src="images/navbar.jpg" alt="NavBar design" />

This is the current navigation bar at the moment. Keep it simple for the MVP and base functionalities. 
The main feature here is to show whether the user is signed in and provides the means to sign out.

### Book Card
This is the Grid items to divide to different book registered to the current user.

<img src="images/grid%20Book%20Card.jpg" alt="Book Card Design"/>

At the moment the Book Card is used to represent the books owned by the user. This will be used also later on to make add button?