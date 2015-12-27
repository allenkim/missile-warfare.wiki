After all the dependencies are installed, run

`node server.js`

Then, you should be able to access your project through the port that was designated.
In this case, we use port 3000, so typing `localhost:3000` should work. If you would like to host the game on a local router, run your favorite text editor on server.js. Around the top, there should be a line like:

`app.set('ipaddr', "127.0.0.1");`

Change the IP address inside the quotes to match the IP address given to your computer by the router. You can run `ipconfig` in your terminal to figure out what IP address you have. If all goes well, running `node server.js` should work normally. If it complains about ADDR NOT AVAIL, then the IP address you typed in is not your actual address.

Once it's working, all you should still see is a black window when you serve the page on your browser.
To confirm everything is working, inspect the console and you should see that Phaser was loaded properly.
Additionally, in your terminal where you ran `node server.js`, you should see the message that a user connected.

Once the main menu is loaded, use the arrow keys to navigate through the buttons. Right now, only the Start Game button is functional. Press SPACE to start. You should see a triangle you can control using your arrow keys and shoot projectiles with SPACE. Press between Q and W to toggle between different projectile types. Once another player logs on and also goes into Start Game, you will be able to see each other and try to shoot each other down.