Here we describe the different parameters you can write in the template files for Flipper and how they work. You can take a look at the [/resources/example](https://github.com/hmi-utwente/Flipper-2.0/tree/master/src/main/resources/example) for the implementation of these parameters.

# Template File
A template file contains several components:
* The information state (required)
* Javascript (optional)
* Templates (at least one required) 

In a nutshell, a template file could look like this:
``` xml
<behaviourtemplates>
 <is name="this">
  ...
 </is>
 <javascript>
  ...
 </javascript>
 <template id="first">
  ...
 </template>
 ...
  .
 ...
 <template id="last">
  ...
 </template>
</behaviourtemplates>
```
## Information State 
The information state, containing context of your dialogue, user input and other information is described in JSONString format as shown below. To access it, you always start with `is.*`, where * is the field in the JSONString you want to access.

``` xml 
<is name="this">
 {
   "a" : "true"
   "b" : "foo",
   "c" : "bar",
   "init" : "false",
   "d" : {
          "o" : "foo",
          "array": [3,5,7],
         }
 }
</is>
```
Tag: `<is></is>` (required)

Attributes:
* `name` (required): which particular information state you want to define, for example 'is.behaviour', where the name would be 'behaviour'.

## Javascript
In Flipper it is possible to use Javascript. The Nashorn engine is used for evaluating Javascript, which contains all Javascript functionality up to ECMAScript 5.1. You can write your own functions, or you can load Javascript libraries in the resources folder of your Java project (see ...).

``` xml
 <javascript>
  function f(arg){
   return arg + arg;
  }

  function shiftArray(arg){
   arg.shift();
   return arg;
  }
 </javascript>
```
Tag: `<javascript></javascript>` (optional)

## Templates
Here we show a dummy template file in its fullest. In the following section we will describe each element in more detail.

``` xml 
<template id="x" name="y" conditional="false">
 <preconditions> 
  <condition>is.this.a</condition>
  <method name="someMethod" is="is.this.b" is_type="JSONString">
   <object persistent="javaObject" class="javaClass">
    <constructors>
     <value class="String" is="is.this.b"/>
    </constructors>
   </object>
   <arguments>
    <value is_type="JSONString" is="is.this"/>
    <value class="String" constant="agent"/>
   </arguments>
  </method>
 </preconditions>
 <initeffects>
  <assign is="is.this.init">true</assign>
 <initeffects>
 <effects>
  <assign is="is.this.c">f(is.this.b)</assign>
  <method name="someOtherMethod">
   <object class="staticClass">
   </object>
   <arguments>
    <value class="Boolean" constant="true"/>
   </arguments> 
  </method>
  <checktemplates regexpr="x2"></checktemplates>
  <checktemplates isregexpr="is.this.c"></checktemplates>
 </effects> 
</template> 
```
### Template
Tag: `<template></template>` (required at least one)

Attributes: 
* `id` (required): the ID of the template in `String` format, is required for each template, but does not need to be unique
* `name` (optional): the name of the template in `String` format, usually a more readable version of the ID
* `conditional` (optional): is by default set to `false`, but can be set to `true` to only call this template whenever the ID is explicitly checked
Fields: preconditions, effects, initeffects
### Preconditions
Tag: `<preconditions></preconditions>`

Attributes: 
* `mode` (optional): is default set to `and`, but can be set to `or` for only requiring one of the conditions to be true
Fields: condition, method
#### Condition
Tag: `<condition></condition>`

Content: Can be a Javascript evaluation like  `is.this.b === "hello"`, or directly an information state field `is.this.b`, or call to a Javascript function.
#### Method
Methods are used for doing more complex computations in Java that should not or cannot be done within the templates. They can have return types or be void.

Tag: `<method></method>`

Attributes: 
* `name` (required): Name of the method in String format
* `is` (optional): the part of the information state you want to adjust with this Java method, only applicable if you have a return type method.
* `is_type` (optional), if the argument is of type JSONString, this should be set to `is_type="JSONString"`. If it is just a value, you don't use the `is_type` argument.

Fields: object, arguments
##### Object
Tag: `<object></object>`

Attributes:
* `class` (required): The Java class you are using the method from.
* `persistent` (optional): If you do not want to construct the class every time you call this method, you should add this parameter, which is the name of the Java instance you want to create.

Fields: constructors
###### Constructors
Constructor arguments are necessary if you want to create an object with certain parameters.

Tag: `<constructors></constructors>`

Fields: value
###### Value
Values are arguments for the given constructor, they can be either parts of the information state, content of a field in the information state or constants.
Tag: `<value/>`

Attributes:
* `is` (optional): the part in the information state you want to use for the constructor
* `is_type` (optional): JSONString if it's not a primitive Java type or String.
* `class` (required): if it's a primitive Java type or String
* `constant` (required): if you use a primitive Java type or String

###### Arguments:
Arguments in the method block to call Java methods with certain parameters.
Tag: `<arguments></arguments`

Fields: value (same values as for parameters for constructors)

### Effects
Assign
Behaviour
#### Initial Effects
### Methods
Persistence
Constructors
Arguments
Type
IS

## Database