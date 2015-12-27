* public - Stores the files for serving static web pages
  * assets
    * This folder stores the assets of the game such as images or music
  * game
    * The zeroth state that initializes Phaser and adds in all the following states.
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
