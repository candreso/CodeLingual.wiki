# Prerequisites
In order to build and run this project locally, you must first clone a CodeLingual repository.  
### If you are planning on contributing to this project: 
* Read our Contribution Guide (COMING SOON)!
* **Fork** [this](https://github.com/candreso/CodeLingual) repo, then clone your fork.
  * This project adheres to the Fork-and-Branch workflow. For more information on what this workflow is and how it works, check out [this article](https://blog.scottlowe.org/2015/01/27/using-fork-branch-git-workflow/). 
### If you do not plan on contributing, and just want to run the application locally:
* Clone the main CodeLingual repository, found [here](https://github.com/candreso/CodeLingual).
## How to Build the Project (for the first time)
### Windows Instructions
1. Open up a terminal. (This can be done in VS Code, Powershell, or Windows Terminal.)
2. Navigate to the CodeLingual root directory, wherever you cloned the repo. 
3. Enter `npm run win-install-all` to install all server and client dependencies (including devDependencies), and wait for all dependencies to install. (This may take a minute.)  
4. 
### Linux Instructions

## How to Run the Project 
Open up 2 terminals either from VS Code or your preferred terminal.

Running the server: We will be using nodemon, a library that automatically restarts nodejs code upon saving, on the server.
Run "npm run server" without the quotes in the top directory where server.js is. Server will run on your http://localhost:8080/

Running the client (React): React directory is in the "client" folder. Our client side will have its own package.json and node/modules just like our server side code will. You need to cd into the client folder and run "npm run start" which will start your react app at http://localhost:3000/

I (@Xapollon430) also made a .gitignore file so we can put folders inside it that we dont want pushed. For example .env, 2 different node modules (our client and server side because these folders are too big to push and pull). This means that our dependencies like react, express, mongodb will not be downloaded when you clone the repository, so you have to run "npm install" in the server directory and client directory to get our dependencies so your code works.
When you run "npm install" npm will locate the package.json file and read the dependencies inside to see what it needs to download. This is why MERN teams never push or pull node/modules because the package.json will always have a blueprint of what needs to be downloaded on the go.