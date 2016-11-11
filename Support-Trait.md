Trait is introduced from version 1.0.0. SDK should accept things both using trait or not using trait. 
Changes in v1.0.0 is listed in this PR: https://github.com/KiiPlatform/thing-if-JSSDK/pull/155

In this page, expected/unexpected usages are list with snippets for the changed API.

### Command APIs
In this section only list APIs in ThingIFAPI. APIAuthor has the similar usages.
#### 1. ThingIFAPI#postNewCommand and PostCommandRequest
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
- Unexpected usages
 - Target thing of command is using trait, but non trait actions passed. SDK does not validate command format, and server must return error, then SDK return validation error. 
 - Target thing of command is not using trait, but trait actions passed. SDK does not validate command format, and server must return error, then SDK return validation error. 
 - Target thing of command is using trait, and invalid trait actions passed(trait alias not existing or action is not defined in the trait). SDK does not validate command format, and server must return error, then SDK return validation error.
 - Target thing of command is using trait, actions is combined with trait actions and non trait actions. SDK does not validate command format, and server must return error, then SDK return validation error.
   For example of the following snippet:
   ```
     var basicAlias = "BasicFeaturesAlias";
     var basicActions = [{"turnPower": true}, {"setPresetTemperature": 25}];
     var nonTraitActions = {"setPresetHumidity": 50}
     var commandActions = [{basicAlias: basicActions}, nonTraitActions];
     var request = new ThingIF.PostCommandRequest(commandActions);
     api.postNewCommand(request).then(function(request) {
     }).catch(function(err){
        // error must be returned
     });      
   ```
#### 2. Command and query command APIs
There are 2 APIs to query command: ThingIFAPI#listCommands and ThingIFAPI#getCommand. Since the actions and actionResults in Command class are array of Object instance, before extracting single action or result developer must confirm trait alias first.

### Trigger APIs

#### 1. Command trigger APIs: ThingIFAPI#postCommandTrigger/patchCommandTrigger 
In command trigger, there are 2 parts must concern about trait, command and condition. 

- Expected usages
 - both condition and command without trait. The target of command and condition of things can be same or different.

   ```
  var actions = [{"turnPower": true}];
  var commandTargetID = new ThingIF.TypedID(ThingIF.Types.Thing, "another thing to receive command");
  var condition = new ThingIF.Condition(new ThingIF.Equals("power", "false"));
  var statePredicate = new ThingIF.StatePredicate(condition, ThingIF.TriggersWhen.CONDITION_CHANGED);
  var triggerCommandObject = new ThingIF.TriggerCommandObject(actions, commandTargetID);
  var request = new ThingIF.PostCommandTriggerRequest(triggerCommandObject, statePredicate);
  api.postCommandTrigger(request).then(function(trigger) {
    // Do something
  }).catch(function(err){
    // Error handling
  });
   ```

 - both condition and command using trait. The target of command and condition of things are same.
   - Single trait

     ```
  var traitAlias = "BasicFeatureAlias";
  var actions = [{traitAlias: [{"turnPower": true}]}];
  var commandTargetID = new ThingIF.TypedID(ThingIF.Types.Thing, "another thing to receive command");
  var condition = new ThingIF.Condition(new ThingIF.Equals("power", "false", traitAlias));
  var statePredicate = new ThingIF.StatePredicate(condition, ThingIF.TriggersWhen.CONDITION_CHANGED);
  var triggerCommandObject = new ThingIF.TriggerCommandObject(actions, commandTargetID);
  var request = new ThingIF.PostCommandTriggerRequest(triggerCommandObject, statePredicate);
  api.postCommandTrigger(request).then(function(trigger) {
    // Do something
  }).catch(function(err){
    // Error handling
  });
     ```

    - Multiple traits

      ```
  var basicAlias = "BasicFeatureAlias";
  var humidityAlias = "HumidityAlias";
  var humidityActions = {humidityAlias: [{"setHumidity": 30}]};
  var clause1 = ThingIF.Equals("power", "true", basicAlias);
  var clause2 = ThingIF.Range.greaterThan("humidity", 80, humidityAlias);
  var condition = new ThingIF.Condition(new ThingIF.And(clause1, clause2));
  var statePredicate = new ThingIF.StatePredicate(condition, ThingIF.TriggersWhen.CONDITION_TRUE);
  var triggerCommandObject = new ThingIF.TriggerCommandObject(actions);
  var request = new ThingIF.PostCommandTriggerRequest(triggerCommandObject, statePredicate);
  api.postCommandTrigger(request).then(function(trigger) {
    // Do something
  }).catch(function(err){
    // Error handling
  });
      ```

 - both condition and command using trait. The target of command and condition of things are different(cross thing command trigger).
   - Use same trait for the two things

     ```
  var traitAlias = "BasicFeatureAlias";
  var actions = [{traitAlias: [{"turnPower": true}]}];
  var commandTargetID = new ThingIF.TypedID(ThingIF.Types.Thing, "another thing to receive command");
  var condition = new ThingIF.Condition(new ThingIF.Equals("power", "false", traitAlias));
  var statePredicate = new ThingIF.StatePredicate(condition, ThingIF.TriggersWhen.CONDITION_CHANGED);
  var triggerCommandObject = new ThingIF.TriggerCommandObject(actions, commandTargetID);
  var request = new ThingIF.PostCommandTriggerRequest(triggerCommandObject, statePredicate);
  api.postCommandTrigger(request).then(function(trigger) {
    // Do something
  }).catch(function(err){
    // Error handling
  });
     ```

    - Use different traits for the 2 things

      ```
  var commandHumidityAlias = "HumidityAlias";
  var conditionBasicAlias = "BasicFeatureAlias";
  var conditionHumidityAlias = "HumidityAlias2";

  var actions = {commandHumidityAlias: [{"setHumidity": 30}]};
  var clause1 = ThingIF.Equals("power", "true", conditionBasicAlias);
  var clause2 = ThingIF.Range.greaterThan("humidity", 80, conditionHumidityAlias);
  var condition = new ThingIF.Condition(new ThingIF.And(clause1, clause2));
  var statePredicate = new ThingIF.StatePredicate(condition, ThingIF.TriggersWhen.CONDITION_TRUE);
  var commandTargetID = new ThingIF.TypedID(ThingIF.Types.Thing, "another thing to receive command");
  var triggerCommandObject = new ThingIF.TriggerCommandObject(commandTargetID);
  var request = new ThingIF.PostCommandTriggerRequest(triggerCommandObject, statePredicate);
  api.postCommandTrigger(request).then(function(trigger) {
    // Do something
  }).catch(function(err){
    // Error handling
  });
      ```
 - condition and target of command are different things(cross thing command trigger), and one thing using trait and another thing not using trait. 

   The following snippet is for non trait command and trait enabled condition(target thing of command is not using trait, and condition of thing is using trait). The opposite usage is similar, so it is not listed in this document. 

   ```
  var conditionBasicAlias = "BasicFeatureAlias2";
  var conditionHumidityAlias = "HumidityAlias2";

  var actions = [{"setHumidity": 30}];
  var clause1 = ThingIF.Equals("power", "true", conditionBasicAlias);
  var clause2 = ThingIF.Range.greaterThan("humidity", 80, conditionHumidityAlias);
  var condition = new ThingIF.Condition(new ThingIF.And(clause1, clause2));
  var statePredicate = new ThingIF.StatePredicate(condition, ThingIF.TriggersWhen.CONDITION_TRUE);
  var triggerCommandObject = new ThingIF.TriggerCommandObject(actions);
  var request = new ThingIF.PostCommandTriggerRequest(triggerCommandObject, statePredicate);
  api.postCommandTrigger(request).then(function(trigger) {
    // Do something
  }).catch(function(err){
    // Error handling
  });
   ``` 

- Unexpected usages
 - only command is invalid. The unexpected usages for this cases can refer to Command APIs
 - only condition is invalid.
  - Condition of thing is using trait, but clause in condition doesn't using trait
  - Condition of thing is not using trait, but clause in condition uses trait
  - Condition of thing is using trait, but clause in condition combined with non trait clause and trait clause. 
    
    It can happen when using And/Or clause, combining simple clauses, while some clauses are using trait but some clauses are not using trait. For example: 

    ```
  var conditionHumidityAlias = "HumidityAlias2";
  var clause1 = ThingIF.Equals("power", "true");
  var clause2 = ThingIF.Range.greaterThan("humidity", 80, conditionHumidityAlias);
  var condition = new ThingIF.Condition(new ThingIF.And(clause1, clause2));
  var statePredicate = new ThingIF.StatePredicate(condition, ThingIF.TriggersWhen.CONDITION_TRUE);
  var commandTargetID = new ThingIF.TypedID(ThingIF.Types.Thing, "another thing to receive command");
  var triggerCommandObject = new ThingIF.TriggerCommandObject(commandTargetID);
  var request = new ThingIF.PostCommandTriggerRequest(triggerCommandObject, statePredicate);
  api.postCommandTrigger(request).then(function(trigger) {
  }).catch(function(err){
    // Error should be returned.
  });
     
    ```
 - both command and condition are invalid. Combined with the above unexpected usages. 

#### 2. Servercode trigger APIs: ThingIFAPI#postServercodeTrigger/patchServercodeTrigger
In servercode trigger, there is only 1 part must concern about trait: condition.
The usages can refer the condition of command trigger. 
  
