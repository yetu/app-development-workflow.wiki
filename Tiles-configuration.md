Disclaimer: This page is in progress and should be read only for reviewing purpose. 

In the overview of [how to develop an app for the yetu-plattform](https://github.com/yetu/app-development-workflow/wiki/How-to-develop-Apps-for-the-yetu-platform%3F#application-tiles) there are is a general introduction of how you can define the visual representation of your tile for your app on the yetu-platform. This page give you more detailed information for the different types of tiles you can design. 

The tile is an entry point for your application, which looks the same on all screens (pc,tv,mobile). The tile representation is generated in the homescreen from a manifest file (JSON Format). To find this manifest.json, we need the url, where it is hosted. This is an information you have to provide to the development team, when you have your application ready. 

The following sections describe the different fields you can set in a manifest. 

#tileType (obligatory)
We need this tile type to differ between feeds, pins and apps. As you as app developer only provide apps, 
you should add here always `app`.

#label or logo (one is obligatory)
The label or the logo is placed on the left top corner of your tile. For the label please write plain text and for the logo add a url to the image.

TODO: add logo size, label should be not that long

#color

#text

#backgroundColor (obligatory)
Please define a backgroundColor for your tile. Please use hexadecimal format for that. 
Example: `"backgroundColor":"#784FA3"` 

#backgroundImage
Define in this field the url to your background image.
The background image should be not bigger than 200px X 200px. Be aware, that it is place on bottom left corner of the tile. 

#description
The description of your tile is not visible for the user, but it is used as search content, when the user searches for tiles on the homescreen.

#category
The category defines the group, where the tile is placed on TV. Currently we have no group concept implemented on the other clients.

The category could be one category or an Array of categories.
Example: `"category": ["Services", "Video"]`

As well these categories are search values for your tile on the homescreen.

#target
This field defines, if your application is opened externally in a new tab or as an iFrame with in the homescreen, when the user clicks on the tile.
* add `"target":"_blank"` for external loading
* do not put the field or leave it empty for loading in iFrame



#controlsType (obligatory)
This type define which type of controls you are using on your tile and could be:
* `simpleText` there is no control there. You only have static content on your tile.
* `updateValDeprecated` it will be loaded a value from the source you define, but this value is only loaded once
* `arrowsControls` you can have one value, which you can decrease or increase and which is updated via a pull request in a certain interval 
* `form` you can define forms, which will be added as parameters to the url, when you press the commit btn
* `updateVal` you can place one value, which is updated via a pull request in a certain interval 

Currently this updating mechanism is implemented as a sequential pull request, but this will change in future. (NOTE: SHOULD WE ADD HERE POSSIBILITY OF OUR MESSAGE QUE?)

#source
#control
#form