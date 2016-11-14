Trait is introduced from version 1.0.0. 
This document lists the snippets for the use cases of trait support. 

## Introduce Trait to existing service.

### Expected usage

Developer defined thing type `MyAirConditioner`, and firmware verson `v1`. 
Then defined trait `AirConditioner` and trait version `1`, with actions and states 

```
{
      "dataGroupingInterval": "15_MINUTES",
      "actions": [
        {
          "turnPower": {
            "description": "Turn the power on/off",
            "payloadSchema": {
              "type": "boolean"
            }
          }
        },
        {
          "setPresetTemperature": {
            "description": "Configure the preset temperature",
            "payloadSchema": {
              "maximum": 40,
              "type": "integer",
              "minimum": 10
            }
          }
        }
      ],
      "states": [
        {
          "currentTemperature": {
            "description": "The current temperature of the room",
            "payloadSchema": {
              "maximum": 60,
              "type": "integer",
              "minimum": -20
            }
          }
        }
      ]
}
```

Then defined a trait alias 'BasicFeaturesAlias' with thing type `MyAirConditioner`, firmware version `v1`, trait `AirConditioner` and trait version `1`. 

For the first time, app needs to update thing type and firmware version to use trait.

```

api.updateThing("MyAirConditioner").then(function(){
  return api.updateFirmwareVersion("v1");
}).then(function(){
  // Onboard the thing
}).catch(function(error) {
  // handle error
})
```

After onboarding, mobile app can send command to the thing with trait.

```
// already finished to onboard
var traitAlias = "BasicFeatureAlias";
var actions = [{traitAlias: [{"turnPower": true}]}];
var request = new ThingIF.PostCommandRequest(actions);
api.postNewCommand(request).then(function(command) {
   // Do something
}).catch(function(err){
   // Error handling
  });
```

