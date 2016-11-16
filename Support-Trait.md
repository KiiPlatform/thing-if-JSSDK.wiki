Trait is introduced from version 1.0.0. 
This document lists usages of SDK for supporting trait based on use cases. An example system is used to better understand. 

# Table of Contents

  * [Example System](#example-system)
  * [Use Cases](#use-cases)
    * [1 Introduce trait to existing service](#1-introduce-trait-to-existing-service)
      * [1.1 Expected Usage](#11-expected-usage)
      * [1.2 Unexpected Usage](#12-unexpected-usage)
    * [2 Update Firmware Version](#2-update-firmware-version)
      * [2.1 Expected Usage](#21-expected-usage)
      * [2.2 Unexpected Usage](#22-unexpected-usage)
    * [3 Deprecate existing capability](#3-deprecate-existing-capability)
      * [3.1 Expected Usage](#31-expected-usage)
      * [3.2 Unexpected Usage](#32-unexpected-usage)
    * [4 Use External Trait](#4-use-external-trait)
      * [4.1 Expected Usage](#41-expected-usage)
  * [Error for the APIs](#error-for-the-apis)

# Example System
The example used in this documentation is an air conditioner system under the home environment. A mobile app of this system enables end user to send command to change the environment data of the room(like temperature, humidity, and etc.) and managing trigger, which can trigger command based on the state of air conditioner(for example, to keep temperature of the room to 27 degree, need a trigger can trigger a command to change temperature 27 degree, when temperature of room is greater than that value sensing by the air conditioner).  A thing app of this system is running on the air conditioner can directly connect to kii server and is waiting for the command or updating its sates (temperature/humidity) periodically. 

This system was developed without using trait in version 1. In this version, mobile app can send command `turnPower` and/or `setPresetTemperature` to air conditioner. The state of air conditioner has `power`, and `currentTemperature`. The mobile retrieves history states of temperature and show it in graph based simply on the modified date or average temperate every five minutes. 

Since trait can provide better way to describe capability of thing, and can validate the actions and state in server. This system started to use trait in version 2.

This system added new feature to enable users to set humidity of the room through this air conditioner in version 3. Action `setPresetHumidity` and state `currentHumidity` were added.

For some season the system disabled the action `turnPower`, the user needs to turn on/off power manually in version 4. Action `turnPower` and state `power` were removed in this version.

# Use cases

## 1 Introduce Trait to existing service
For the system was not using trait for thing and starting to use trait in new version, it falls into this use case. Like version 2 of air conditioner system. 

### 1.1 Expected usage
In this section list the exception steps to this use case. 

#### 1.1.1 Define thing type, firmware version, trait, trait version and trait alias
Developer defined thing type `MyAirConditioner`, and firmware version `v2`(to explicit the version 2 of the system). 

Then defined trait `AirConditioner` and trait version `1`, with the following actions and states 

```
{
      "dataGroupingInterval": "5_MINUTES",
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

Then defined a trait alias 'BasicFeaturesAlias' with thing type `MyAirConditioner`, firmware version `v2`, trait `AirConditioner` and trait version `1`. 

#### 1.1.2 Onboarding

#### 1.1.3 Update thing type and firmware version for thing

For the first time, app needs to update thing type and firmware version to use trait.

```

api.updateThingType("MyAirConditioner").then(function(){
  return api.updateFirmwareVersion("v1");
}).then(function(){
  // following operations 
}).catch(function(error) {
  // handle error
})
```

#### 1.1.4 Send command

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

#### 1.1.5 Create Trigger

```
  var traitAlias = "BasicFeatureAlias";
  var actions = [{traitAlias: [{"setPresetTemperature": 25}]}];
  var condition = new ThingIF.Condition(new ThingIF.GreaterThan("currentTemperature", 30, traitAlias));
  var statePredicate = new ThingIF.StatePredicate(condition, ThingIF.TriggersWhen.CONDITION_CHANGED);
  var triggerCommandObject = new ThingIF.TriggerCommandObject(actions);
  var request = new ThingIF.PostCommandTriggerRequest(triggerCommandObject, statePredicate);
  api.postCommandTrigger(request).then(function(trigger) {
    // Do something
  }).catch(function(err){
    // Error handling
  });
```
#### 1.1.6 Update firmware version, and define trait, trait version, and trait alias

It is normal to introduce new features to existing system. Developer must update both mobile app and thing app. In the example system, when the air conditioner system is updated to version 3, a new feature introduced to allow user control the humidity of the room through the air conditioner.

Developer updates the firmware version(`v3`), define new trait, trait version and trait alias for the thing type `MyAirCondition`. 

To make humidity controlling capability reusability, developer add new trait `HumidityController` and trait version `1`

```
{
      "dataGroupingInterval": "1_MINUTES",
      "actions": [
        {
          "setPresetHumidity": {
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

Developer defined trait alias `HumidityAlias` with trait `HumidityController`, trait version `1` for firmware version `v3`

Developer defined trait alias `BasicFeaturesAlias` with trait `AirConditioner`, trait version `1` for firmware version `v3`


#### 1.1.7 Update firmware version using SDK

```
api.updateFirmwareVersion("v3").then(function(){
  // Do something
}).catch(function(error) {
  // handle error
})
```

#### 1.1.8 send command with new trait

```
// already finished to onboard
var traitAlias = "HumidityAlias";
var actions = [{traitAlias: [{"setPresetHumidity":50}]}];
var request = new ThingIF.PostCommandRequest(actions);
api.postNewCommand(request).then(function(command) {
   // Do something
}).catch(function(err){
   // Error handling
});
```

#### 1.1.9 Create trigger with new trait

```
  var basicFeaturesAlias = "BasicFeatureAlias";
  var humidityAlias = "HumidityAlias";
  var humidityActions = {humidityAlias: [{"setPresetHumidity": 50}]};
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

#### 1.1.10 Query history non trait and ungrouped state 
Mobile app tracks all history state of temperature, which were introduced from version 1. It needs to get the history states of temperature before using trait separately, since the history state is stored in different time series bucket with the one after using trait. 

```
var dateFrom // Date instance.
var dateTo // Date instance.
var timeRange = new ThingIF.TimeRange(dateFrom, dateTo);
var request = new ThingIF.QueryStateRequest(timeRange);
// ungrouped results
var api.queryStates(request).then(function(historyResults){
  var historyStates = historyResults.getResults();
}).catch(function(err){
  // handle the error
});

```

#### 1.1.11 Query history trait enabled and ungrouped states

To query the thing state after using trait for air conditioner, need to provide alias. 

```
var dateFrom // Date instance.
var dateTo // Date instance.
var timeRange = new ThingIF.TimeRange(dateFrom, dateTo);
var request = new ThingIF.QueryStateRequest(timeRange, null, null, "BasicFeatureAlias");

// ungrouped results
var api.queryStates(request).then(function(historyResults){
  var historyStates = historyResults.getResults();

}).catch(function(err){
  // handle the error
});

```
#### 1.1.12 Combine ungrouped results
Combine ungrouped results of step 10 and step 11 to get all history state of temperatures.

#### 1.1.13 Query history non trait and grouped state 
To make graph of average temperature for every 5 minute. Mobile app must query grouped history state and provide aggregation method. It still need to separately call queryState method to get history state before used trait. 

```
var dateFrom // Date instance.
var dateTo // Date instance.
var timeRange = new ThingIF.TimeRange(dateFrom, dateTo);
var aggregation = new ThingIF.Aggregation(ThingIF.AggregationType.MEAN, "average", "currentTemperature", "integer");
var request = new ThingIF.QueryStateRequest(timeRange, true, aggregation)
// grouped results
var api.queryStates(request).then(function(historyResults){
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

#### 1.1.14 Query history trait enabled and grouped states

To query the thing state after using trait for this thing, need to provide alias. 

```
var dateFrom // Date instance.
var dateTo // Date instance.
var timeRange = new ThingIF.TimeRange(dateFrom, dateTo);
var aggregation = new ThingIF.Aggregation(ThingIF.AggregationType.MEAN, "average", "currentTemperature", "integer");
var request = new ThingIF.QueryStateRequest(timeRange, true, aggregation, "BasicFeatureAlias")

// grouped results

var api.queryStates(request).then(function(historyResults){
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
#### 1.1.15 Combine grouped results
Combine grouped results of step 13 and step 14 to get all average temperature every 5 minutes.

### 1.2 Unexpected usage

#### 1.2.1 Mobile App has been updated but Thing App has not been updated.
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
        //when recognise need update firmware version, inform user to execute firmware update operation
      }else{
          // handle the error
      }
   } else {
      // handle other error
   }
});
```

#### 1.2.2 Mobile App has not been updated but Thing App has been updated.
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
        // if error contains the target firmware version, and the target firmware version number is greater than current firmware version, should inform end-user to update mobile app
      }else{
          // handle the error
      }
   } else {
      // handle other error
   }
});
```

#### 1.2.3 Uses who hasn’t applied updates both for Mobile App and Thing App
For this usage, if trait is introduced for this update, but both mobile app and thing app haven't apply the update. There will be not error. 

#### 1.2.4 Trigger defined before Trait has been introduced is fired.
For this usage, when user is checking the trigger list for the status of trigger, should inform user the disabled ones. 

```
api.listTriggers().then(function(queryResult){
   var triggers = queryResult.results;
   for(var i in triggers) {
     var trigger = triggers[i];
     if(trigger.disabled){
        //Show the disabled trigger to user
     }
   }
})
```

#### 1.2.5 Time Series Bucket is already used to store States.
Before using trait, time series states storage is enabled when onboarding providing with dataGroupingInterval. However, you can not change after all. If using trait, the history thing states after introduced trait to thing, were stored by dataGroupingInterval of trait. These 2 dataGroupingInterval are coexisting. 

## 2 Update Firmware Version
This use case happens when system updates to new version. 

For example, in air condition system version 3. It needs to update firmware version in mobile app/thing app once in the first launch after downloaded the new version of apps.
### 2.1 Expected usage
refer [step 7](#117-update-firmware-version-using-sdk) ~ [step 12](#1115-combine-grouped-results) of expected usage of Introduce Trait to existing service.

### 2.2 Unexpected usage

#### 2.2.1 New alias has same name but different trait is bound to it. 
Since the definition of trait alias done by developer through REST API or in developer portal, it is out of control of mobile app/SDK
#### 2.2.2 New alias has different name. 
Since the definition of trait alias done by developer through REST API or in developer portal, it is out of control of mobile app/SDK
#### 2.2.3 Adds new alias to released version. 
Since the definition of trait alias done by developer through REST API or in developer portal, it is out of control of mobile app/SDK

## 3 Deprecate existing capability
Like version 4 in example system. 
### 3.1 Expected usage

#### 3.1.1 Remove `turnPower` of trait `AirConditioner` in version 2

```
{
      "dataGroupingInterval": "5_MINUTES",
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
#### 3.1.2 Define firmware version, trait alias

Define firmware version `v4`. 
Define trait alias `BasicFeaturesAlias` with firmware version `v4`, trait `AirConditioner`, and trait version `2`
Define trait alias `HumidityAlias` with firmware version `v4`, trait `HumidityTrait`, and trait version `1`

#### 3.1.3 Create trigger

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

### 3.2 Unexpected usage
#### 3.2.1 Version inconsistency: old Thing App. 
Not handle in SDK
#### 3.2.2 Version inconsistency: old Mobile App.
Inform end user to update the mobile app by checking error.
```
var traitAlias = "BasicFeatuersAlias";
var actions = [{traitAlias: [{"turnPower":false}]}];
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
#### 3.2.3 Existing Trigger
When command triggered by existing trigger, and this command has the removed action. The error should only bee noticed by end user. So not handle in mobile app/SDK

## 4 Use External Trait

### 4.1 Expected usage
Step like `Introduce Trait to existing service`

# Error for the APIs

## ThingIFAPI#postNewCommand

## ThingIFAPI#postCommandTrigger

## ThingIFAPI#patchCommandTrigger

## ThingIFAPI#postServercodeTrigger

## ThingIFAPI#patchServercodeTrigger

## ThingIFAPI#updateFirmwareVersion

## ThingIFAPI#updateThingType
