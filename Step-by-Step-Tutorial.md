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
      var app = angular.module('youtubevideo', ['ionic']);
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

As you see the code, I also change the name of the app from `starter` to `youtubevideo`. 

Don't forget to open up index.html and change the `<body ng-app="starter">` into `<body ng-app="youtubevideo">`.

**Step 6: Create an controller - the business logic - for the app to get the YouTube Data we want.**

     app.controller('mycontroller', function($scope, $http){
       $scope.videos = [];
     });

We need Angular $scope and $http service to connect with YouTube using YouTube API V3. We also create an empty videos array to store the videos we get from YouTube. For now, we will just copy and paste some dummy data to populate the videos model. 

    $scope.videos = [
    {
      title: "My first video",
      date: "1-1-2015",
      thumbnails: "http://i.ytimg.com/vi/bJp1ptX4F3M/maxresdefault.jpg",
    }, 
    {
      title: "My second video",
      date: "5-7-2015",
      thumbnails: "http://i.ytimg.com/vi/NA2VerbOyt0/maxresdefault.jpg",
    }
    ]

Now connect the controller to our index.html page:

Change `<body ng-app="youtubevideo">` to `<body ng-app="youtubevideo" ng-controller="mycontroller">`. 

While we at it, let's update the html template to display the dummy data. 

    <div class="list card" ng-repeat="video in videos">
          <div class="item item-text-wrap">
            <h2>{{video.title}}</h2>
            <p><i class="ion ion-ios-calendar-outline"></i> {{video.date | limitTo: 10}}</p>
          </div>
          <div class="item item-image">
              <img ng-src="{{video.thumbnails}}">
          </div>
          <div class="item item-divider">
            <button class="button button-outline button-block button-positive">
              Share this Video
            </button>
          </div>
        </div>

So in here, we use the Ionic card directive. More info how to use it here: [http://ionicframework.com/docs/components/#card-showcase](http://ionicframework.com/docs/components/#card-showcase)
To populate the dummy data, we use the standard angularJS loop directive - ng-repeat. It just act like a for loop and loop tho all the object in the videos array and display it on the HTML. For more info about ng-repeat, take a look at Angular official docs here: [https://docs.angularjs.org/api/ng/directive/ngRepeat](https://docs.angularjs.org/api/ng/directive/ngRepeat)

We also use the awesome [Ionicons](http://ionicons.com/). And the ionic outline button for the share button. 

Please save the project and review what you have done with $ ionic serve. Right now, it is also a good time to review your app on iOs or Android simulators. In your terminal, type

`$ ionic platform add ios`

`$ ionic platform add android`

If you have not installed iOs simulator, now it is a good time to add it as well if you are on a mac. 

`$ npm -g install ios-sim`

If you have xcode installed in your mac, running follow command will deploy your app onto iOs simulator:

`$ ionic emulate ios -lc`

You can also see the code and console logging via Safari developer tool. If everything looks alright, let move on to get some real data. 

**Step 7: Connect with YouTube using YouTube API V3.**

Change our controller code into this: 

    app.controller('mycontroller', function($scope, $http){
        $scope.videos = [];

        $scope.youtubeParams = {
          key: 'AIzaSyAnAi9xKNqI_xNGDKHtFZrInz5l_QkMqNs',
          type: 'video',
          maxResults: '5',
          part: 'id,snippet',
          q: 'creatorup',
          order: 'date',
          channelId: 'UCeEqIv7lVwOOLnwxuuhQFuQ',
        }

        $http.get('https://www.googleapis.com/youtube/v3/search', {params:$scope.youtubeParams}).success(function(response){
          angular.forEach(response.items, function(child){
            console.log (child);
          });
        });

      });

Please refer here to get your own [YouTube API V3 Key](https://developers.google.com/youtube/registering_an_application). Also, take a look at YouTube Search API structure here: [https://developers.google.com/youtube/v3/docs/search/list](https://developers.google.com/youtube/v3/docs/search/list)

We use the angular $http service here to get the data from YouTube. For more info about $http service, take a look at the official docs: [https://docs.angularjs.org/api/ng/service/$http](https://docs.angularjs.org/api/ng/service/$http)

Now open your developer console, you should see 5 objects return by YouTube. Make sure you get these 3 objects before moving forward. If you did not receive the objects or there is error, make sure your YouTube API key is corrected and your channel ID is corrected. Also, make sure your "q" search term is not too narrow. 

After successfully get the 5 objects and logged it onto the console. Change `console.log (child);` to `$scope.videos.push(child);` in order to push the data into videos array. We will use this array to display data with [ng-repeat](https://docs.angularjs.org/api/ng/directive/ngRepeat) directive provided by AngularJS. 

**Step 8: Update the view (the index.html) using [Ioinc Card](http://ionicframework.com/docs/components/#card-images) to create a beautiful card display.**

Update index.html like this:

    <body ng-app="youtubevideo" ng-controller="mycontroller">
    <ion-pane>
      <ion-header-bar class="bar-positive">
        <h1 class="title">My Video App</h1>
      </ion-header-bar>
      <ion-content>
        <div class="list card" ng-repeat="video in videos">
          <div class="item item-text-wrap">
            <h2>{{video.snippet.title}}</h2>
            <p>{{video.snippet.publishedAt | limitTo: 10}}</p>
          </div>
          <div class="item item-image">
            <img ng-src="{{video.snippet.thumbnails.high.url}}">
          </div>
          <div class="item item-divider">
            <button class="button button-outline button-block button-positive">
              Share this Video
            </button>
          </div>
        </div>
      </ion-content>
    </ion-pane>
    </body>

In AngularJS we use `{{ }}` to display data (data binding). Video represent each videos inside the data as in ng-repeat. Look at the return data from YouTube so you can find the correct path to the data you need to display onto the Ionic Card. On the feature image, we use ng-src instead of just src to make it Angular. We are loading the featured image from YouTube here. But we want to display the actual YouTube video instead so users can click and play the videos on their devices. Let's do that next. 

**Step 9: Use third party library - [Angular YouTube Embed](https://github.com/brandly/angular-youtube-embed) to display the video.**

Go to [Angular YouTube Embed](https://github.com/brandly/angular-youtube-embed) Github page and follow the instruction to install Angular YouTube Embed via [bower](http://bower.io/)   

Include the necessary javascript files in your index.html and inject Angular YouTube Embed into your Angular module as dependency like so: 

`var app = angular.module('youtubevideo', ['ionic', 'youtube-embed']);`

Inside our controller, we setup some properties for your YouTube player. Put below codes into our controller: 

    $scope.playerVars = {
      rel: 0,
      showinfo: 0,
      modestbranding: 0,
    }

For the complete player variables, check out YouTube doc [here](https://developers.google.com/youtube/player_parameters#Parameters). 

Then we use the Angular YouTube Embed directive on our view (index.html) to display the video like so: 

Replace `<img ng-src="{{video.snippet.thumbnails.high.url}}">` to `<div class="embed-responsive embed-responsive-16by9"><youtube-video class="embed-responsive-item" video-id="video.id.videoId" player-vars="playerVars"></youtube-video></div>` 

The first Div is for responsive video so the video will scale according to screen size. Inside youtube-video directive, we set the video-id and player-vars. Video id is return by YouTube API V3. 

We also need to put below css code into css/style.css to make the video responsive: 

        .embed-responsive {
          position: relative;
          display: block;
          height: 0;
          padding: 0;
          overflow: hidden;
        }

        .embed-responsive.embed-responsive-16by9 {
          padding-bottom: 56.25%;
        }

        .embed-responsive-item {
          position: absolute;
          top: 0;
          bottom: 0;
          left: 0;
          width: 100%;
          height: 100%;
          border: 0;
        }

Save all the files and review the app on your browser. You should see the YouTube video populated. 


Step 10: Upload your app onto Ionic View to test on REAL devices without going tho App store.

Now the app is done, you can follow my other guide here on how to publish your app on Google Play Store and Apple App Store. But if you can't wait to share your app to your friends and family on REAL devices, we can use another wonderful service Ionic provides - Ionic View. 

First, Head over to Ionic platform signup page to get signed up: [https://apps.ionic.io/signup](https://apps.ionic.io/signup)

Then, in your command line, we can use Ionic CLI to upload your app like so: 
`$ ionic upload`

After it is done. install the 'Ionic View' app from the App Store. Log in with your credentials. Once logged in, you should see the app you uploaded previously. Now tell your friends and celebrate! 

**Step 11: Introducing Wordpress REST API [http://wp-api.org/](http://wp-api.org/) **

If you want to control your own data, have your own data backend without writing a single line of server codes, WordPress is here to rescue. Let's assuming you already have a WordPress site, and want to display your post (or custom post) on your mobile app. We will wire up your Wordpress site with 3 simple plugins and turn it into a REST API server. 

Go to your wp-admin backend, and install following 3 plugins:
[WP REST API](https://wordpress.org/plugins/json-rest-api/) 

[Advanced Custom Fields](https://wordpress.org/plugins/advanced-custom-fields/)

[WP REST API Custom Fields](https://wordpress.org/plugins/wp-rest-api-custom-fields/)


Advanced Custom Fields (ACF) is to create custom field to store any meta you want for you mobile app (and your website of course). We want to add 1 extra custom field to our post called youtube_video_id to store our YouTube ID. So we can display our YouTube video just like using YouTube API. WP REST API Custom Fields is a plugin to make ACF available to WP REST API. 

Go ahead and create coupled new posts with a new category name "shows". We will only query shows category so not all the posts show up in your app. Now create a custom field in ACF and link them to shows category. Add the YouTube IDs to posts you just created. That's it. Now your posts are ready to show in your Ionic App. 

**Step 12 Add the logic in your controller to get the data from your WordPress site. **

Your shows data will be under this URL: http://yourdomain.com/wp-json/posts?filter[category_name]=shows
So in your app.js, add another $http.get to fetch data from this URL. By now, you should be very familiar with $http service:

    //WordPress intergation
    $scope.posts = [];
    var wordpressUrl = "http://yourdomain.com/wp-json/posts?filter[category_name]=shows";
    
      $http.get(wordpressUrl)
        .success(function(response){
          console.log("Reveived getPosts via HTTP: ", response, status);
          angular.forEach(response, function(child){
            $scope.posts.push(child);
          });
        })
        .error(function(response, status){
          console.log("Error while received response. " + status + response);
        });
 
We also change our template to display our wordpress post instead of YouTube video. Comment out the `<div class="list card" ng-repeat="video in videos">` div and put in a new Ionic card like so:

      <div class="list card" ng-repeat="post in posts">
          <div class="item item-text-wrap">
            <h2>{{post.title}}</h2>
            <p><i class="ion ion-ios-calendar-outline"></i> {{post.date | limitTo: 10}}</p>
          </div>
          <div class="item item-image">
            <div class="embed-responsive embed-responsive-16by9">
              <youtube-video class="embed-responsive-item" video-id="post.meta.youtube_video_id" player-vars="playerVars"></youtube-video>
            </div>
          </div>
          <div class="item item-divider">
            <button class="button button-outline button-block button-positive">
              Share this Video
            </button>
          </div>
        </div>

The ACF data is under the node "meta" in the response data. Test your app in your browser or simulator to see the change. 
