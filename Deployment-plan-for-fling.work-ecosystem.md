A deployment plan for fling.work app ecosystem so we can put it through CI on codeship and then deploy to heroku.

Questions:
1. Do we containerize the whole thing?
2. Do we need to? How does heroku organize the following react components 

Components of the system
- postgreSQL db
- postgraphql node process (as library in express app) running on ``localhost:3001/graphql``
- worker node process (as single .js script)
- react.js app
- nginx to serve front-end, and direct to api



 