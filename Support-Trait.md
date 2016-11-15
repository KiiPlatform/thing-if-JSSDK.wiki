Trait is introduced from version 1.0.0. 
This document lists the snippets for the use cases of trait support. 

## Example System
The example used in this documentation is an air conditioner system. Mobile app enable end user to send command or managing trigger. Thing app is running on the air conditioner device waiting for the command or updating its status periodically. 

This system developed without trait in version 1. In this version, mobile app can send action `setPower` and/or `setPresetTemperature` to air conditioner. The state of air conditioner has `power`, and `currentTemperature`. 

Since trait can provide better way to describe capability of thing, and can validate the actions and state in server. This system started to use trait in version 2. 

This app add new feature to enable users to set humidity of the room through this air conditioner. Action `setPresetHumidity` and state `currentHumidity` were added. 
## Introduce Trait to existing service.

### Expected usage

#### 1. Define thing type, firmware version, trait, trait version and trait alias
Developer defined thing type `MyAirConditioner`, and firmware verson `v1`. 

Then defined trait `AirConditioner` and trait version `1`, with the following actions and states 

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

#### 2. Onboarding

#### 3. Update thing type and firmware version for thing

For the first time, app needs to update thing type and firmware version to use trait.

```

api.updateThing("MyAirConditioner").then(function(){
  return api.updateFirmwareVersion("v1");
}).then(function(){
  // following operations 
}).catch(function(error) {
  // handle error
})
```

#### 4. Send command
Mobile app can send command to the thing with trait.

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

#### 5. Send Trigger
Mobile app can create trigger

```
  var traitAlias = "BasicFeatureAlias";
  var actions = [{traitAlias: [{"turnPower": true}]}];
  var condition = new ThingIF.Condition(new ThingIF.Equals("power", "false", traitAlias));
  var statePredicate = new ThingIF.StatePredicate(condition, ThingIF.TriggersWhen.CONDITION_CHANGED);
  var triggerCommandObject = new ThingIF.TriggerCommandObject(actions);
  var request = new ThingIF.PostCommandTriggerRequest(triggerCommandObject, statePredicate);
  api.postCommandTrigger(request).then(function(trigger) {
    // Do something
  }).catch(function(err){
    // Error handling
  });
```
#### 6. Update firmware version, and add trait, trait version, and trait alias
When new feature introduced, developer update the firmware version(`v2`), define new trait, trait version and trait alias for the thing type `MyAirCondition`. 

Developer add new trait `HumidityTrait` and trait version `1`

```
{
      "dataGroupingInterval": "1_MINUTES",
      "actions": [
        {
          "setHumidity": {
            "description": "Set the humidity of room",
            "payloadSchema": {
              "type": "integer"
            }
          }
        }
      ],
      "states": [
        {
          "currentHumidity": {
            "description": "The current humidity of the room",
            "payloadSchema": {
              "maximum": 0,
              "type": "integer",
              "minimum": 100
            }
          }
        }
      ]
}
```

Developer defined trait alias `HumidityAlias` with trait `HumidityTrait`, trait version `1` for firmware version `v2`

Developer defined trait alias `BasicFeaturesAlias2` with trait `AirConditioner`, trait version `1` for firmware version `v2`


#### 7. Update firmware version using SDK

```
api.updateFirmwareVersion("v2").then(function(){
  // Do something
}).catch(function(error) {
  // handle error
})
```

#### 8. send command with new trait

```
// already finished to onboard
var traitAlias = "HumidityAlias";
var actions = [{traitAlias: [{"setHumidity":50}]}];
var request = new ThingIF.PostCommandRequest(actions);
api.postNewCommand(request).then(function(command) {
   // Do something
}).catch(function(err){
   // Error handling
});
```

#### 9. Send trigger with new trait

```
  var basicFeaturesAlias = "BasicFeatureAlias2";
  var humidityAlias = "HumidityAlias";
  var humidityActions = {humidityAlias: [{"setHumidity": 50}]};
  var clause1 = new ThingIF.Equals("power", "true", basicFeaturesAlias);
  var clause2 = new ThingIF.Range.GreaterThan("currentHumidity", 70, humidityAlias);
  var and = new ThingIF.And(clause1, clause2);
  var condition = new ThingIF.Condition(and);
  var statePredicate = new ThingIF.StatePredicate(condition, ThingIF.TriggersWhen.CONDITION_TRUE);
  var triggerCommandObject = new ThingIF.TriggerCommandObject([humidityActions]);
  var request = new ThingIF.PostCommandTriggerRequest(triggerCommandObject, statePredicate);
  api.postCommandTrigger(request).then(function(trigger) {
    // Do something
  }).catch(function(err){
    // Error handling
  });
```

#### 10. Query history non trait state 

The history state is stored in different bucket with the bucket after using trait, so need to query state separately. 

```
var dateFrom // Date instance.
var dateTo // Date instance.
var timeRange = new ThingIF.TimeRange(dateFrom, dateTo);

// ungrouped results
var api.queryStates(timeRange, false).then(function(historyResults){
  var historyStates = historyResults.getResults();
  for(var i in historyStates) {
    var state = historyStates[i];
    // handle each state. 
  }
}).catch(function(err){
  // handle the error
});

// grouped results

var api.queryStates(timeRange, true).then(function(historyResults){
  var groupedResults = historyResults.getResults();
 
  for(var i in groupedResults) {
    var groupedResult = groupedResults[i];
    for (var j in groupedResult.results) {
      // use groupedResult.rangeFrom or groupedResult.rangeTo
      var state = groupedResult.results[j];
      // handle the state
    }
  }
}).catch(function(err){
  // handle the error
});
```

#### 11. Query history trait enabled states

To query the thing state after using trait for this thing, need to provide alias( can provide firmware version additional). 

```
var dateFrom // Date instance.
var dateTo // Date instance.
var timeRange = new ThingIF.TimeRange(dateFrom, dateTo);

// ungrouped results
var api.queryStates(timeRange, false, null, "BasicFeatureAlias", "v1").then(function(historyResults){
  var historyStates = historyResults.getResults();
  for(var i in historyStates) {
    var state = historyStates[i];
    // handle each state. 
  }
}).catch(function(err){
  // handle the error
});

// grouped results

var api.queryStates(timeRange, true, null, "BasicFeatureAlias", "v1").then(function(historyResults){
  var groupedResults = historyResults.getResults();
 
  for(var i in groupedResults) {
    var groupedResult = groupedResults[i];
    for (var j in groupedResult.results) {
      // use groupedResult.rangeFrom or groupedResult.rangeTo
      var state = groupedResult.results[j];
      // handle the state
    }
  }
}).catch(function(err){
  // handle the error
});
```

### Unexpected usage

#### Mobile App has been updated but Thing App has not been updated.
In this usage, developer already update mobile app to handle new firmware, when app recognised firmware version need to update, must update firmware version.

```
var traitAlias = "HumidityAlias";
var actions = [{traitAlias: [{"setHumidity":50}]}];
var request = new ThingIF.PostCommandRequest(actions);
api.postNewCommand(request).then(function(command) {
}).catch(function(err){
   // Error handling
   if (err.name == ThingIF.Errors.HttpError) {
      if(err.body.errorCode == "COMMAND_TRAIT_VALIDATION") {
        //when recognise need update firmware version, inform user to execute firmware update operation, then
        api.updateFirmwareVersion("v2").then(function(){
          // do something
        }).catch(function(error) {
          // handle error
        })
      }else{
          // handle the error
      }
   } else {
      // handle other error
   }
});
```

#### Mobile App has not been updated but Thing App has been updated.
Developer need to update mobile app.

```
var traitAlias = "HumidityAlias";
var actions = [{traitAlias: [{"setHumidity":50}]}];
var request = new ThingIF.PostCommandRequest(actions);
api.postNewCommand(request).then(function(command) {
}).catch(function(err){
   // Error handling
   if (err.name == ThingIF.Errors.HttpError) {
      if(err.body.errorCode == "COMMAND_TRAIT_VALIDATION") {
        // if error contains the target firmware version, should inform end-user to update mobile app, then
        return
      }else{
          // handle the error
      }
   } else {
      // handle other error
   }
});
```

#### Uses who hasn’t applied updates both for Mobile App and Thing App
For this usage, if trait is introduced for this update, but both mobile app and thing app haven't apply the update. There will be not error. 

#### Trigger defined before Trait has been introduced is fired.
For this usage, user must check the trigger list for the status of trigger, so there is not special snippets for this usage. 

#### Time Series Bucket is already used to store States.
Before using trait, time series states storage is enabled when onboarding providing with dataGroupingInterval. However, you can not change after all. If using trait, the history thing states after introduced trait to thing, were stored by dataGroupingInterval of trait. These 2 dataGroupingInterval are coexisting. 

## Update Firmware Version

### Expected usage
refer [step 7](https://github.com/KiiPlatform/thing-if-JSSDK/wiki/Support-Trait#7-update-firmware-version-using-sdk) ~ step 12 of expected usage of Introduce Trait to existing service.

### Unexpected usage

#### New alias has same name but different trait is bound to it. 
Not handle in mobile app/SDK
#### New alias has different name. 
Not handle in mobile app/SDK
#### Adds new alias to released version. 
Not handle in mobile app/SDK

## Deprecate existing capability

### Expected usage

#### 1. Remove `setPower` of trait `AirConditioner` in version 2

```
{
      "dataGroupingInterval": "15_MINUTES",
      "actions": [
        {
          "turnPower": {
            "description": "Turn the power on/off",
            "payloadSchema": {
              "type": "boolean"
            },
            "removed": true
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
#### 2. Define firmware version, trait alias

Define firmware version `v3`. 
Define trait alias `BasicFeaturesAlias` with firmware version `v3`, trait `AirConditioner`, and trait version `2`
Define trait alias `HumidityAlias` with firmware version `v3`, trait `HumidityTrait`, and trait version `1`

#### 3. Sed trigger

```
  var basicFeaturesAlias = "BasicFeatureAlias";
  var humidityAlias = "HumidityAlias";
  var humidityActions = {humidityAlias: [{"setHumidity": 50}]};
  var clause = new ThingIF.Range.GreaterThan("currentHumidity", 70, humidityAlias);
  var condition = new ThingIF.Condition(clause);
  var statePredicate = new ThingIF.StatePredicate(condition, ThingIF.TriggersWhen.CONDITION_TRUE);
  var triggerCommandObject = new ThingIF.TriggerCommandObject([humidityActions]);
  var request = new ThingIF.PostCommandTriggerRequest(triggerCommandObject, statePredicate);
  api.postCommandTrigger(request).then(function(trigger) {
    // Do something
  }).catch(function(err){
    // Error handling
  });
```

### Unexpected usage
#### Version inconsistency: old Thing App. 
Not handle in SDK
#### Version inconsistency: old Mobile App.
Inform end user to update the mobile app by checking error.
```
var traitAlias = "BasicFeatuersAlias";
var actions = [{traitAlias: [{"setPower":false}]}];
var request = new ThingIF.PostCommandRequest(actions);
api.postNewCommand(request).then(function(command) {
}).catch(function(err){
   // Error handling
   if (err.name == ThingIF.Errors.HttpError) {
      if(err.body.errorCode == "COMMAND_TRAIT_VALIDATION") {
        //check whether is because the action removed, inform user to update mobile app, then
        return;
      }else{
          // handle the error
      }
   } else {
      // handle other error
   }
});
```
#### Existing Trigger
When command triggered by existing trigger, and this command has the removed action. The error should only bee noticed by end user. So not handle in mobile app/SDK

## Use External Trait

### Expected usage
Step like `Introduce Trait to existing service`