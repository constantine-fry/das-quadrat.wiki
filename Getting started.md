### Getting started

1. Create your application [here](https://foursquare.com/developers/register).

   ![](https://raw.github.com/Constantine-Fry/Foursquare-API-v2/master/img/site1.png)

2. Set the URL scheme in your info.plist
CFBundleURLTypes -> CFBundleURLName -> CFBundleURLSchemes -> {app_id}
![](https://github.com/Constantine-Fry/Foursquare-API-v2/blob/master/img/plist.png?raw=true)

3. Add handleURL: method in application:openURL:sourceApplication:annotation: method.
 ```swift
 func application(application: UIApplication, openURL url: NSURL, sourceApplication: String?, annotation:  AnyObject?) -> Bool {
     return Session.sharedSession().handleURL(url)
 }
 ```
4. Setup DasQuadrat to use your credentials

 ```swift
func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool {
       let client = Client(clientID:       "FOO.................FOO",
                           clientSecret:   "BAR.................BAR",
                           redirectURL:    "testapp123://foursquare")
       var configuration = Configuration(client:client)
       configuration.mode = "foursquare" // or "swarm"
       configuration.shouldControllNetworkActivityIndicator = true
       Session.setupSharedSessionWithConfiguration(configuration)
       return true
}
```