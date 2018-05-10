# Documentation
Here we describe the different parameters you can write in the template files for Flipper and how they work. You can take a look at the [/resources/example](https://github.com/hmi-utwente/Flipper-2.0/tree/master/src/main/resources/example) for the implementation of these parameters.

# Template File
## Information State `<is></is>`
Attributes:
* `name` (required): which particular information state you want to define, for example 'is.behaviour', where the name would be 'behaviour'.
## Templates
Attributes: 
* `id` (required): the ID of the template in `String` format, is required for each template, but does not need to be unique
* `name` (optional): the name of the template in `String` format, usually a more readable version of the ID
Fields: preconditions, effects, initeffects
### Preconditions
Attributes: mode [and(default)|or]
Fields: condition, method
#### Condition
Text: IS-variable
#### Method
Attributes: name [String], is [IS-String], is_type [JSONString]
Fields: object, constructors, arguments
#### Effects
Assign
Behaviour
#### Initial Effects
### Methods
Persistence
Constructors
Arguments
Type
IS
## Javascript
Nashorn ECMAScript 5.1
## Information State
Attributes: name
Text: JSONString of information state, always root is 'is'.
## Database