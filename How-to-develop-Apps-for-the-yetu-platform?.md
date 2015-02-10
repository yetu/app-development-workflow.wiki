_Disclaimer: This is a working version and content is subject to change._

# **The yetu Smart Home Platform**

The yetu smart home platform consists of a home _gateway_ and a private _cloud_. The gateway is installed in the household and bridges different communication protocols between IOT devices to overcome interoperability issues. yetu then provides a household API to incorporate access to these things and data they produce, in smart home web applications and delivers these services across different screens. To capture one of the most used screens in the homes, the gateway also connects to the TV via HDMI.

yetu provides a _home screen_ as one common place for the user to access smart home applications.

![](https://github.com/yetu/app-development-workflow/blob/master/images/screens.png)

Although the household API can be used without an application being present on the home screen, it is highly recommended to use it for a couple of reasons:

* Visibility - Being the one location that makes it easy for users to get to all of their smart home applications, a service presented right here will always be in sight and likely be used more often. Besides that, opening the application is just one click away.
* At-a-a-glance information - Dynamic tiles offer possibilities to push information to them, directly display it and by that increase the value of the tile and service behind it.
* On the TV - Only services that show up on the home screen will also be configurable to appear and be accessible on the TV screen as well.

## **How to start?**

yetu is purely web based, so you can start building a web application, which will be loaded in a frame of yetu's home screen. This makes it easy for users to return to the home screen again. Your web app can use API's of any other web service and will be hosted by you.

A user will add your app to the home screen by using the yetu Discover Store. To be able to add your app to the Store, you need a Developer ID. yetu also currently curates applications and will work closely together with you before adding it. If you are interested please [get in touch with us](mailto: dev-support@yetu.com), so we can provide a Developer ID and give you further guidance.

## **yetu Discover Store**

![Discovery Store](https://github.com/yetu/app-development-workflow/blob/master/images/appstore.png)

For your application to become available in the Discover Store, some information needs to be provided by you (e.g. Logo, Description, Pictures,...). After that yetu will add it to the store. Again, we currently work together closely with interested application developers to add services to the store.

## **yetu Home Screen**
yetu’s home screen pulls in different services and makes them available from one place. This place is completely configurable by every person individually, so only services that are relevant are added manually via the Discovery Store and can then be arranged in a preferred way. On the home screen there are different types of tiles, which link to or open applications.

### **Application Tiles**
Tiles are placed in the grid of the homescreen dashboard. The following image shows the grid with some example tiles as well as self generated pins within it.







Opened application in home screen.
 
There are different tile types that can be provided when added to the home screen. Basic ones, which are static, tiles with dynamic values, form tiles and tiles with control elements.

![heating tile](https://github.com/yetu/app-development-workflow/blob/master/images/tile_nest.png)
Example for a tile with controls, to change the heating.

A basic tile can have
a label,
an appUrl,
a background image,
a background color,
a text, and
a logo.
a controlsType, which have to be simpleText.
Logo, background color and text are optional.

The appUrl is the link to your application and not visible for the user, but when he clicks on the tile, your application is opening in a new tab or in the detail view of our homescreen.

The previous images shows an example tile, which uses all this information: a simple Twitter app. 
The first image shows how the tile is placed, when the user enters the homescreen. If he or she hovers over the tile, the shortened text is shown completely. Nevertheless it should not be to long and fit in the 200px x 200px tile size with a padding of 25px for all sides.
(Please note that in this example the text is hard-coded and static!)
(info) If you do not use a logo and a text, then your label is shown instead of the logo as well as it is placed instead of the text. This appearance does not comply with the yetu design rules. So although it is functionally possible, we want you to not apply this configuration for your tile.


## **User Management**

yetu APIs use the OAuth 2.0 protocol for authentication and authorization. For more information about OAuth 2.0 protocol please refer to:

[http://tools.ietf.org/html/rfc6749](http://tools.ietf.org/html/rfc6749)

All applications follow a basic pattern when accessing a yetu API using OAuth 2.0. These are: 

1. Obtain OAuth 2.0 credentials (currently there is no developer-console, please contact to : dev-support@yetu.com)
2. Obtain an access token from the yetu Oauth2 Provider/Authorization Server.
3. Send the access token to an API.


## **Notification Service**

yetu Notification service is used for propagating information to clients or to devices(e.g. PC, TV, Mobile). There are many use cases for notification system, here are some of them

* Displaying events from devices(e.g. detection of flood, smoke)
* Displaying value on a tile (e.g. displaying energy consumption across screens)
* Communicating with different screens (e.g. Sending video from PC to TV)

Each user and device establishes a connection to what is called "Outbox" and receives notifications over this persistent connection.

Notifications are delivered via "Inbox" and authorization currently is handled via OAuth2.0 protocol. Therefore any application that would like to send a notification to the users needs to send the message to the inbox service. The payload is a JSON-defined property list, here is an example:

```
{
    "token": "ACCESS_TOKEN",
    "payload": {
        "event": "value",
        "data": {
            "value": 6767
        },
        "timeToLive": 10000
    }
} 
```

## **Houselhold API - Devices in the home**
yetu's Household API will provide access to things in the home. It is currently undergoing extended changes and will be published here, when done.

## Component Overview
