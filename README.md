# Coffee Shop Full Stack

## Full Stack Nano - Udacity final project

Udacity has decided to open a new digitally enabled cafe for students to order drinks, socialize, and study hard. But they need help setting up their menu experience.

You have been called on to demonstrate your newly learned skills to create a full stack drink menu application. The application must:

1. Display graphics representing the ratios of ingredients in each drink.
2. Allow public users to view drink names and graphics.
3. Allow the shop baristas to see the recipe information.
4. Allow the shop managers to create new drinks and edit existing drinks.


### Backend

The `./backend` directory contains a completed Flask server with SQLAlchemy module to simplify data needs. It has api endpoints, configurations, and integration with Auth0 for authentication.

### Frontend

The `./frontend` directory contains a complete Ionic frontend to consume the data from the Flask server.

### How to Run:
The backend is just a flask application which can be ran with python, make sure you install all dependencies.
    - py ./backend/src/api.py
The frontend is a little more tricky, since it was built quite some time ago it will require older versions of node.
    - Make  sure youre using node version 14
    - Use npm start to run it
    - if you already have node version 14 installed but you are using a newer one, you can use npm use 14.... to switch back.
