Welcome to the boo-react wiki!

The configuration json file is divided into sections that consist of references, settings, and implementation of game assets.
Most of the build will be within the configuration file. [config.json]
# CONFIG LAYOUT

# game
this section defines the game type and what resolution the game is to be loaded in
```Json
"game": {
    "gameType": "slot",     // [slot/roulette]    
}
```
# renderer
```Json
"renderer": {
    "resolution": 0,     // [0,1,2] 0: Auto, 1: x1, 2: x2
    "landscapeAllowed": true,
    "portraitAllowed": true,
    "antialias": false
}
```
# orientationLayoutManager
# gridOverlay
# assets
## images
```Json
"assets": {
    "images": {
        "game": {
            "common": {
                "baseUrl": "assets/images/common/",
                "files": {
                    "browserBG": { "url": "browserBg.jpg" },
                    "browserBGP": { "url": "browserBgP.jpg" },

                    /** A sprite sheet (image file with more than 1 sprite) attributes are set in a json file.   
                    *   Symbols, animations and spine animations come in sprite sheet form. */

                    "reelSymbols": { "url": "symbols/reelSymbols@1x-0.json" },  
                }
            },
        }
    },
```
## sounds
```Json
"sounds": {
    game": {
        "common": {
            "baseUrl": "assets/sounds/",   //root folder for all sound files
            "files": {
                "bgSound": { "url": "baseBed.m4a", "sourceLevelOverride": 0.7 }    // "soundID": { "url": soundName.m4a" }, sourceLevelOverride overrides the volume
            }
        }
    }
},
```
## fonts
```Json
"fonts": {
    "game": {
    "common": {
        "baseUrl": "assets/fonts/common/",
        "files": { "AlfaSlabOne-Regular": { "url": "AlfaSlabOne-Regular.ttf" }
        ...
    }
},
```
## texture Maps
# soundPlayer
Sounds settings are configured here,  The setting ID's can be referenced throughout the games
```Json
"soundPlayer": {
    "type": "CHSoundPlayer",
      "soundConfig": {
            ...
            "fadeInHRBonusMusic": {   {// <-- Fades  in sounds
                "name": "hrBonusMusic",
                "loop": true,
                "fadeOptions": {
                    "from": 0,
                    "to": 1,
                    "duration": 100
                }
            },
            "orbLand": [{ "name": "orbLand0" }, { "name": "orbLand1" }, { "name": "orbLand2" }, { "name": "orbLand3" }, { "name": "orbLand4" }], {// <-- An Array of Sounds

     }
},
```
# gameState 
```JavaScript
"gameState": {
    "type": "SlotGameState"
},
```
# connection
```JavaScript
"connection": {
    "type": "GamesysSlotConnection",
    "reelSetIndexAdjustment": 
},
