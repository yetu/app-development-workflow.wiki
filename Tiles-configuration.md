Disclaimer: This is a working version and content is subject to change

In the overview of [how to develop an app for the yetu-plattform](https://github.com/yetu/app-development-workflow/wiki/How-to-develop-Apps-for-the-yetu-platform%3F) you already could read some general introduction of how you can define the visual representation of your tile for your app on the yetu-platform. This page give you more detailed information for the different types of tiles you can design. 

The tile is an entry point for your application, which looks the same on all screens (pc,tv,mobile). The tile representation is generated in the homescreen from a manifest file, which is in json format. To find this manifest.json, we need the url, where it is hosted. This is an information you have to provide to the development team, when you have your application ready. 

The following sections describe the different fields you can set in a manifest. 

#tileType (obligatory)
#controlsType (obligatory)
#label (obligatory)
#description
#category
#target
#logo
#text
#backgroundColor (obligatory)
#backgroundImage
#source
#control
...