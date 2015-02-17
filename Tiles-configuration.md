Disclaimer: This page is in progress and should be read only for reviewing purpose. 

In the overview of [how to develop an app for the yetu-plattform](https://github.com/yetu/app-development-workflow/wiki/How-to-develop-Apps-for-the-yetu-platform%3F#application-tiles) there is a general introduction of how you can define the visual representation of your tile for your app on the yetu-platform. This page give you more detailed information for the different types of tiles you can design. 

#The tile in general
The tile is an entry point for your application, which looks the same on all screens (pc,tv,mobile). The tile representation is generated in the homescreen from a manifest file (JSON Format). To find this manifest.json, we need the url, where it is hosted. This is an information you have to provide to the development team, when you have your application ready. 

#The visual values for the tiles
Here are some formating values, which are defined by us. If you think, you really need to change them, please contact us. But we want to provide a consistent user interface for the user. So changes should be really an exception.

* width: 200px
* height: 200px
* padding: 25px
* font
  * font-family: source_sans_prolight (open source font provided by Adobe)
  * webkit-font-smoothing: antialiased
  * font-size: 20px

#Fields in the manifest.json to define the tile

The following sections describe the different fields you can set in a manifest. 

##tileType (obligatory)
We need this tile type to differ between feeds, pins and apps. As you as app developer only provide apps, 
you should add here always `app`. 

##label or logo (one is obligatory)
The label or the logo is placed on the left top corner of your tile. For the label please write plain text and for the logo add a url to the image.

###Rules for the logo
Logo should be not higher then 56px and width should be not more then 150px.
The logo should be white or black depending on the background color.
The logo should not use any 3D effects.

###Rules for the label
Please be aware, that the label should fit in one line with the width of 160px with the given font size (see [here](https://github.com/yetu/app-development-workflow/wiki/Tiles-configuration#the-visual-values-for-the-tiles)).

##backgroundColor (obligatory)
Please define a backgroundColor for your tile. Please use hexadecimal format for that. 
Example: `"backgroundColor":"#784FA3"` 

##backgroundImage
Define in this field the url to your background image.
The background image should be not bigger than 200px X 200px. Be aware, that it is placed on bottom left corner of the tile. 

##text
The text is placed and the bottom of the tile and is two lines. You can define more than this two lines, then the text is faded out and on hovering the user see the full text. Be aware that the text should fit with given font size (see [here](https://github.com/yetu/app-development-workflow/wiki/Tiles-configuration#the-visual-values-for-the-tiles)) in a 160px x 160px square .

If you do not use a logo and a text or a value (see sections [controls](https://github.com/yetu/app-development-workflow/wiki/Tiles-configuration#controls) or [source](https://github.com/yetu/app-development-workflow/wiki/Tiles-configuration#source)) , then your label is shown instead of the logo as well as it is placed instead of the text. This appearance does not comply with the yetu design rules. So although it is functionally possible, we want you to not apply this configuration for your tile.

##color
You can as well define the color for text and title. When you do not define this field, the default color is white. Please use only white and black as text color. 

`"color":"white|black"`

##description
The description of your tile is not visible for the user, but it is used as search content, when the user searches for tiles on the homescreen.

##category
The category defines the group, where the tile is placed on TV. Currently we have no group concept implemented on the other clients.

The category could be one category or an Array of categories.
Example: `"category": ["Services", "Video"]`

These categories are as well search values for your tile on the homescreen.

##url
The url of the website, which should be opened, when the user clicks on the tile. 

##target
This field defines, if your application is opened externally in a new tab or as an iFrame with in the homescreen, when the user clicks on the tile.
* add `"target":"_blank"` for external loading
* do not put the field or leave it empty for loading in iFrame

##controlsType (obligatory)
This type define which type of controls you are using on your tile and could be:
* `simpleText` there is no control there. You only have static content on your tile.
* `updateValDeprecated` it will be loaded a value from the source you define, but this value is only loaded once
* `arrowsControls` you can have one value, which you can decrease or increase and which is updated via a pull request in a certain interval 
* `form` you can define forms, which will be added as parameters to the url, when you press the commit btn
* `updateVal` you can place one value, which is updated via a pull request in a certain interval 

Currently this updating mechanism is implemented as a sequential pull request, but this will change in future. (NOTE: SHOULD WE ADD HERE POSSIBILITY OF OUR MESSAGE QUE?)

##source
The source is used to define a specific url, which allows the tile to render the data which will be returned.

If the tileType is `app` and the controlsType is `updateValDeprecated`, the url should provide data in the following format:

```
  {
    "value": Number|Array of Numbers //value which is shown
    "unit": "" //any kind of unit, which should be displayed
  }
```

This data is then shown in the tile. If there is an array, the first value is shown. If you add a visualization of the data, you see a graph showing the values you provide in the array. The color determines the color, which fills out the space under the line in the graph.

```
"visualization": {
   "type": "graph",
   "color": "#492C6D"
}
```

If the tileType is `feed`, this url is the url, which provides a rssFeed. //SHOULD WE ADD THIS? DO WE WANT TO HAVE STATIC FEEDS? IF YES, THIS HAVE TO BE EXPLAINED MORE DEEPLY.

##controls

Controls could be in the one hand only a value which is sequentially updated and optionally the two buttons, which decrease or increase these value. On the other hand there could be a form, which contains input fields.

###action, buttons, sequentialUpdate
//TODO: Define, when we have active tiles ready?
    
```
    "controls": {  
        "action": "http://apps.yetu.me:3003/proxy",  
        "buttons": [  
            {  
                "name":"up",
                "type": "POST",
                "action": "1"
            },
            {
                "name": "down",
                "type": "POST",
                "action": "-1"
            }
        ],
        "sequentialUpdate": {
            "request": {
                "interval": 1000
            }
        }
    }
```
The hover state of the tile defined with the controls fiels above will look like this.
![heating tile](https://github.com/yetu/app-development-workflow/blob/master/images/tile_nest.png)

###form
The form defines some input values. When the user submit these values, they are added as parameters to the url and this url is opened as a webpage in the iFrame on the homescreen. The url is defined in the action field of the form object.

The following json is an example for Deutsche Bahn.

```
"controlsType": "form",
"controls": {
        "form": {
            "action": "http://reiseauskunft.bahn.de/bin/query.exe/dn",
            "fields": [
                {
                    "name": "S",
                    "label": "From",
                    "locationMarker": "true"
                },
                {
                    "name": "Z",
                    "label": "To"
                }
            ]
        }
    }
```

It will result in the following tile:

Normal

![form tile](https://github.com/yetu/app-development-workflow/blob/master/images/form%20example.png)

Writing in the fields

![form tile hover](https://github.com/yetu/app-development-workflow/blob/master/images/form_example_hover.png)