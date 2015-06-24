## Requirements
* [NodeJS](http://nodejs.org/)

First, install all the requirements above.

Then, you'll need to install all the dependencies from `package.json` by running the following command in the project directory:

    npm install

For development we will start out project server using [Grunt](http://gruntjs.com/). Grunt will take care to restarting the server when a back-end file changed, live-reload a page when a front-end file changed, minify CSS/JS and many more.

We install `grunt-cli` globally with the following command:

    npm install grunt-cli -g

Finally, start the server by running:

    npm start

In you browser, navigate to [http://localhost:3000](http://localhost:3000)
    