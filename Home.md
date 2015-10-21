# Missile Warfare

Missile Warfare is a multiplayer projectile game where players will attempt to shoot each other down in an arena setting. 

## Quick Explanation of the Project Directory

* public - Stores the files for serving static web pages
  * assets
    * This folder stores the assets of the game such as images or music
  * game
    * Boot.js
      * The first state that is called that determines preliminary settings and loads the loading bar
    * Preloader.js
      * The state after Boot that loads all the assets needed in the game
    * MainMenu.js
      * The state after Preloader that will act as the main menu for the game
    * Game.js
      * The state that will hold the actual gameplay
    * phaser.min.js
      * Contains all the functionality of Phaser
* views
  * index.html
    * Web page to render for the user to see on their browser
    * This includes all of the Javascript files in the public folder
* .gitignore
  * Used to ignore certain files or directories when tracking changes - quick description of the items within below
  * .DS_Store is a hidden file that is everywhere in OSX that no one wants in their repo
  * node_modules is described below and will not be part of this repo
* package.json
  * Keeps some useful information regarding the project within such as name, version, and most importantly, the project dependencies
* README.md
  * Brief introduction to what this repository is about
* server.js
  * One of the main Javascript files that handles the server logic of this project
* node_modules
  * This is not part of the repo, but will show up locally when you install the dependencies
  * The dependencies from npm install are stored here, so don't worry too much about this folder

## Installing the dependencies

For dependencies, make sure node is installed and run

`npm install`

The above should automatically install all the dependencies included in the package.json

Initially, the following commands were run:

1. `npm install --save ejs`
2. `npm install --save express`
3. `npm install --save socket.io`

Make sure you have Python 2.x.x for socket.io.
For Windows, you may need to run:

`npm install -g node-gyp`

for socket.io to successfully be installed.
-g means that it'll be installed globally as opposed to locally in the directory.

## Testing the Game

After all the dependencies are installed, run

`node server.js`

Then, you should be able to access your project through the port that was designated.
In this case, we use port 3000, so typing `localhost:3000` should work.

At the moment, all you should still see is a black window when you serve the page on your browser.
To confirm everything is working, inspect the console and you should see that Phaser was loaded properly.
Additionally, in your terminal where you ran `node server.js`, you should see the message that a user connected.

If all of this is working, then you're good to go! Try to read through the code and understand what
everything is doing.
