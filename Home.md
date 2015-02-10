Welcome to the app-development-workflow wiki!

**The yetu Smart Home Platform**

The yetu smart home platform consists of a home _gateway_ and a private _cloud_. The gateway is installed in the household and bridges different communication protocols between IOT devices to overcome interoperability issues. yetu then provides a household API to incorporate access to these things and data they produce, in smart home web applications and delivers these services across different screens. To capture one of the most used screens in the homes, the gateway also connects to the TV via HDMI.

yetu provides a _home screen_ as one common place for the user to access smart home applications.

![](http://yetu.com/wp-content/uploads/2014/06/yetu_screens_.png)

Although the household API can be used without being present on the home screen, it is highly recommended to use it for a couple of reasons:

* Visibility - Being the one location that makes it easy for users to get to all of their smart home applications, a service presented right here will always be in sight and likely used more often. Besides that, opening the application is just one click away.
* At-a-a-glance information - Dynamic tiles offer possibilities to push information to them, directly display it and by that increase the value of the tile and service behind it.
* On the TV - Only services that show up on the home screen will also be configurable to appear and be accessible on the TV screen as well.

**How to start?**

yetu is purely web based, so you can start building a web application, which will be loaded in a frame of yetu's home screen. This makes it easy for users to return to the home screen again. Your web app can use API's of any other web service and will be hosted by you.

A user will add your app to the home screen by using the yetu Discover Store. To be able to add your app to the Store, you need a Developer ID. yetu also currently curates applications and will work closely together with you before adding it.

[Request Developer ID now.](mailto: dev-support@yetu.com)

**yetu Discover Store**

For the application to become available in the Discover Store, some information needs to be provided by you. After that yetu will add it to the store.

**yetu Home Screen**
- personalized experience

**Active Tiles**
- can be used to provide dynamic information

**User Management**

yetu APIs use the OAuth 2.0 protocol for authentication and authorization. For more information about OAuth 2.0 protocol please refer to:

[http://tools.ietf.org/html/rfc6749](http://tools.ietf.org/html/rfc6749)

All applications follow a basic pattern when accessing a yetu API using OAuth 2.0. These are: 

1. Obtain OAuth 2.0 credentials (currently there is no developer-console, please contact to : dev-support@yetu.com)
2. Obtain an access token from the yetu Oauth2 Provider/Authorization Server.
3. Send the access token to an API.


**Notification Inbox**
- push values from app to tile

**Houselhold API - Devices in the home**
- get access to things in the home