Step 1: Customizing Cordova's config.xml file

Go to your project root and open config.xml file in your text editor. 

First thing to change is your App's human readable name. Replace the name inside `<name></name>` to `<name>My Awesome App</name>`

Second, change the id value inside  `<widget id="com.ionicframework.youtubevideo931295" version="0.0.1" xmlns="http://www.w3.org/ns/widgets" xmlns:cdv="http://cordova.apache.org/ns/1.0">` to your reverse domain name. For example, `id="com.creatorup.app"`. This is important. The id is the unique identifier when you publish your app on iOs or Android. In iOs, this will be your bundle ID. In Android, this will be your package name. 

Third, if you are updating your app. Please change your version number to a higher value. If this is your first time publishing the app, you do not need to change that.

If you want your app only in portrait mode, you can add this line in the xml file as well:
`<preference name="orientation" value="portrait" />`

For more customization information, please visit [Cordova Official Site](https://cordova.apache.org/docs/en/4.0.0/config_ref_index.md.html)

