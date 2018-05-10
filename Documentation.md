# Tutorial

## Templates
Attributes: id [String], name [String], conditional[boolean]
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