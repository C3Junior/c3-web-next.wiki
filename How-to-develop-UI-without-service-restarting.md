# How to develop UI without service restarting

For UI lightweight prototyping [json-server](https://github.com/typicode/json-server) NPM package is used. It's a lightweight HTTP-server which can return static content (HTML, CSS, etc) and also provides user with REST-API, bound to simple JSON file.

### Steps to run server from root project directory
1. Run `npm install bower -g` to install bower globally.
2. Run `npm install` to install all necessary packages.
3. Run `bower install` to install all bower dependencies.
4. Run `npm start` to start server.