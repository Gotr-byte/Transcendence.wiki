Hey everyone, I have been thinking about a docker workflow for our team and created two processes that we could use. One is development and the second is deployment

The backend, as far as we have it now, works in a docker container for deployment only, which makes sense to me. I would like to explain how it works:

1. Pull/clone from our github
2. Make sure docker is running
3. Run “make up” --> will start backend and database container
4. wait
5. You can see our database on localhost:3001/api/
6. To remove the containers you can use make down
7. To remove the image you can use make clean

I would suggest that the development process happens locally. Because changing code inside a running docker would add another layer of complexity to our development process, on top we would need to gather more knowledge on docker.

To develop the code locally I implemented a second docker-compose file, it will start only the database in a docker container. After starting the container, you need to install the npm dependencies and generate the prisma client. If you like you could use nodemon locally on your machine it will restart the server automatically, if changes in the code happen. Here are the steps to run the server locally:

1. If not done, pull/clone from github
2. Make sure docker is running
3. Run “make dev_up” --> will run only the db container
4. Go to ./backend/
5. Run “npm install”  --> to install dependencies
6. Run “yarn prisma generate” --> generates the prisma client for our prisma scheme (ORM tool)
7. Optional: “npm install nodemon” --> Install nodemon (flag -g for a global installation)
8. Run “npm run start:dev” or “nodemon”
9. Work on your code!
10. To remove the containers you can use make dev_down
11. To remove the image you can use make dev_clean

If code was developed, you can try to run it inside the deploy environment  simply with "make up". 
I’m not an expert in this, but that’s what I figured out in the last days. From what I read, its common practice to develop locally and and then deploy the developed code afterwards. I hope you can benefit from this and that it helps us to have a structured workflow. 

Since we didn’t yet work on a frontend I didn’t implement anything but I would propose to do it in a similar way.

If I you have any questions or remarks regarding this docker workflow please tell me 🙂 