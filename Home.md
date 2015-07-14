Welcome to How to Create a Hybrid Mobile App with Ionic Framework demo app wiki! Below is a step by step guide to recreate this app from scratch. Let's start! 

**Step 1: Make sure you have installed Node.js**

Open Terminal from you Mac or PC, type in
   
`$ node -v`

If you do not see a version number, please install [node.js](https://nodejs.org/)

**Step 2: install the latest Cordova and Ionic command-line tools.**

`$ npm install -g cordova ionic`

**Step 3: Follow the [Android](http://cordova.apache.org/docs/en/3.3.0/guide_platforms_android_index.md.html#Android%20Platform%20Guide) and [iOs](http://cordova.apache.org/docs/en/3.3.0/guide_platforms_ios_index.md.html#iOS%20Platform%20Guide) platform guides to install required platform dependencies.**

If you have any questions regarding the above 3 steps, please reference to [Ionic Official Getting Started](http://ionicframework.com/getting-started/). 

Check all the installation by typing `$ ionic info` in your command line tool to check version number of all the required pieces.

**Step 4: Create an new blank project with Ionic CLI tool**

Go into the folder you want your project to be, for example: `$ cd mytestproject/`. Then, use ionic start command to create a new project using blank template:

`$ ionic start youtubevideo blank`

cd into this new folder `$ cd youtubevideo/` and type `$ ionic serve` to start up your project. 

**Step 5: Edit app.js** 

Open the project you just created in your text editor. Look into www/ folder and under js/ folder you can find app.js file - the file control all the logic of the app, that Ionic created for us already. 

Let's make the Angular Module more expressive by introduce an new variable called App like so: 
(function() {
  var app = angular.module('youtubevideo', ['ionic', 'youtube-embed']);
  app.run(function($ionicPlatform) {
    $ionicPlatform.ready(function() {
      if(window.cordova && window.cordova.plugins.Keyboard) {
        cordova.plugins.Keyboard.hideKeyboardAccessoryBar(true);
      }
      if(window.StatusBar) {
        StatusBar.styleDefault();
      }
    });
  });
}());









