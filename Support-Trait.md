Trait is introduced from version 1.0.0. SDK should accept things both using trait or not using trait. 
Changes in v1.0.0 is listed in this PR: https://github.com/KiiPlatform/thing-if-JSSDK/pull/155

In this page, expected/unexpected usages are list with snippets for the changed API.

### Command APIs

#### 1. ThingIFAPI#postNewCommand
- Expected Usage
 - Non trait
   If target thing of the command is not using trait, actions in the command must not include trait. 
   ```
     var actions = [{"setPresetTemperature": 25}, {"turnPower": true}];
     var request = new ThingIF.PostCommandRequest(actions);
     api.postNewCommand(request).then(function(command) {
        // Do something
     }).catch(function(err){
        // Handle error
     });
   ```
 - Using trait
   When trait is using for the target thing of the command. 

   Only single trait is used for actions. 
   
   ```
     var traitAlias = "BasicFeaturesAlias";
     var actions = [{"turnPower": true}, {"setPresetTemperature": 25}];
     var commandActions = [{traitAlias: actions}]
     var request = new ThingIF.PostCommandRequest(commandActions);
     api.postNewCommand(request).then(function(request) {
        // Do something
     }).catch(function(err){
        // Handle error
     });    
   ``` 

   Multiple traits are used for actions. 

   ```
     var basicAlias = "BasicFeaturesAlias";
     var basicActions = [{"turnPower": true}, {"setPresetTemperature": 25}];
     var humidityAlias = "HumidityAlias";
     var humidityActions = {traitAlias: humidityAlias}
     var commandActions = [{basicAlias: basicActions}, {humidityAlias: humidityActions}];
     var request = new ThingIF.PostCommandRequest(commandActions);
     api.postNewCommand(request).then(function(request) {
        // Do something
     }).catch(function(err){
        // Handle error
     });    
   ``` 