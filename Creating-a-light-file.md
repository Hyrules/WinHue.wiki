Creating a light file is quite simple with the new system. Here is an example for the philips hue bulb :

> {
>     "modelid": "LCT001",
>     "name": "Hue Bulb",
>     "type": "Extented color light",
>     "img": {
>       "on": "LCT001_on.png",
>       "off": "LCT001_off.png",
>       "unr": "LCT001_unr.png"
>     },
>     "hue": {
>       "min": "0",
>       "max": "65535"
>     },
>     "bri": {
>       "min": "0",
>       "max": "254"
>     },
>     "sat": {
>       "min": "0",
>       "max": "254"
>     },
>     "ct": {
>       "min": "153",
>       "max": "500"
>     }
>   }

The lt file is simply a text file renamed to lt. It contains JSON code in which all the tags in this example needs to be specified even if not used. Most important tags are modelid , img and max and mins. modelid specifies the light modelid on which the settings are applied. The img tag point to the image of light. There are 3 states that must be specified "on", "off" and "unr" (unreachable). the max and min tags are used to set those properties of the sliders.
All tags show in the example are mandatory. If one tag is missing the app will ignore the lt file. The same applies if the max and min values are overflow or negative. BYTE ( 0 - 254 ) is used for BRI and SAT, USHORT ( 0 -65535) for the HUE and CT. XY colorspace max and min cannot be changed because they are a standard and not something implemented by philips.
The lit file must be located in the root folder of light folder. Images files must be located in lights\images folder. Maximum resolution for images are 64x64 pixels. The icons will only show at that resolution or lower.
Lastly all the tags are mandatory.

NOTE that the sliders background color might not reflect the proper max and min they are supposed to be right now.