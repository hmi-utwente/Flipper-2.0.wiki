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

***

## Information State 
The information state, containing context of your dialogue, user input and other information is described in JSONString format as shown below. To access it, you always start with `is.name.*`, where `name` is the part of the information state in the template file and `*` is the field in the JSONString you want to access. For example, retrieving the value of `is.this.d.o` would result in "foo". When defining the information state, there should be at least one field present.

``` xml 
<is name="this">
 {
   "a" : true
   "b" : "foo",
   "c" : "bar",
   "init" : false,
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


***

## Javascript
In Flipper it is possible to use Javascript. The Nashorn engine is used for evaluating Javascript, which contains all Javascript functionality up to ECMAScript 5.1. You can write your own functions, or you can load Javascript libraries in the resources folder of your Java project (see ...). In the example below you have a function for doubling a value and a function that removes the first element of an array.

We have an [experimental](https://github.com/hmi-utwente/Flipper-2.0/tree/experimental/src/main/java/hmi/flipper2) version of Flipper running here that uses the GraalJS engine for Javascript evaluation. This will be released once the JDK officially supports GraalJS as the replacement for Nashorn. For now it runs slower than Nashorn (about 1/4th of the speed of Nashorn), but it does support Javascript up until at least ECMAScript 8.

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

***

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
   <function id="functionA" class="javaClass2" name="Function A"> </function>
   <javascript>
    <![CDATA[print("Checked functionA")]]>
   </javascript>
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
  <javascript>is.this.c+is.this.b
  </javascript>
  <method name="someOtherMethod">
   <object class="staticClass">
   </object>
   <arguments>
    <value class="Boolean" constant="true"/>
   </arguments> 
  </method>
  <checktemplates regexpr="x2"></checktemplates>
  <checktemplates isregexpr="is.this.c"></checktemplates>
  <behaviour name="saySomething">
   <object class="javaClass.Behaviour">
    <constructors/>
   </object>
   <arguments>
    <value class="Integer" is="is.this.d" is_type="JSONString"/>
   </arguments>
  </behaviour>
 </effects> 
</template> 
```
### Template
A template is in essence an 'if-then' block and contains high level information state update rules.

Tag: `<template></template>` (required at least one)

Attributes: 
* `id` (required): the ID of the template in `String` format, is required for each template, but does not need to be unique
* `name` (optional): the name of the template in `String` format, usually a more readable version of the ID
* `conditional` (optional): is by default set to `false`, but can be set to `true` to only call this template whenever the ID is explicitly checked
Fields: preconditions, effects, initeffects
### Preconditions
Preconditions are the conditions that are checked everytime a `checktemplates()` call is made from the main `FlipperLauncher`.

Tag: `<preconditions></preconditions>`

Attributes: 
* `mode` (optional): is default set to `and`, but can be set to `or` for only requiring one of the conditions to be true

Fields: condition, method
#### Condition
Tag: `<condition></condition>`

Content: Can be a Javascript evaluation like  `is.this.b === "hello"`, or directly an information state field `is.this.b`, or call to a Javascript function.
#### Function
Methods are used for doing more complex computations that do not require the creation of Java instances. They must have a return type of Boolean.

Tag: `<function></function>`

Attributes: 
* `name` (required): Name of the function in String format
* `class` (required): the loaded class with a function that has `name`
* `id` (optional): Used for debugging and dataflow purposes

Fields: arguments
##### Arguments
Arguments in the function block to call Java methods with certain parameters.

Tag: `<arguments></arguments`

Fields: value

###### Value
Values are arguments for the given constructor, they can be either parts of the information state, content of a field in the information state or constants. They can have three different types of constructions (`class`,`constant`), (`class`,`is`) and (`is_type`,`is`).

Tag: `<value/>`

Attributes:
* `class` **XOR** `is_type`(required): `class` if it's a primitive Java type or String **XOR** `is_type`, which is for a JSONString.
* `is` **XOR** `constant` (required): `is` for the part in the information state you want to use **XOR** `constant` if you use a primitive Java type or String

Special Attribute:
* `system` (optional): you can pass `template_id` as an argument for debugging purposes to know which template is currently active.

#### Method
Methods are used for doing more complex computations in Java with Java-instances that should not or cannot be done within the templates. They must have a return type of Boolean.

Tag: `<method></method>`

Attributes: 
* `name` (required): Name of the method in String format
* `is` (optional): the part of the information state you want to adjust with this Java method, only applicable if you have a return type method.
* `is_type` (optional): if the argument is of type JSONString, this should be set to `is_type="JSONString"`. If it is just a value, you don't use the `is_type` argument.

Fields: object, arguments
##### Object
An object is necessary in a method where you want to use Java classes.

Tag: `<object></object>`

Attributes:
* `class` (required): The Java class you are using the method from.
* `persistent` (optional): If you do not want to construct the class every time you call this method, you should add this parameter, which is the name of the Java instance you want to create.

Fields: constructors
###### Constructors
Constructor arguments are necessary if you want to create a Java instance with certain parameters. It needs to be called if you want to have a persistent object.

Tag: `<constructors></constructors>`

Fields: value
###### Value
Tag: `<value/>` (same values as for parameters for the `arguments` of `function`)

###### Arguments:
Arguments in the method block to call Java methods with certain parameters.

Tag: `<arguments></arguments`

Fields: value 

###### Value
Tag: `<value/>` (same values as for parameters for the `arguments` of `function`)

### Effects
#### Assign
Assigns are the way to go to update the information state. You can either assign a constant value, value of another part of the information state or call a Javascript function to edit.

Tag: `<assign></assign>`

Attributes:
* `is` (required): the piece of information state that you want to modify

Content: Can be a primitive type, piece of information state, a call to Javascript.

#### Checktemplates
Checktemplates is a call for checking templates with a certain name. The basic option is that you call `<checktemplates regexpr="x"></checktemplates>`, which means that after the preconditions of the template that calls the checktemplates are true, a template with name `x` is checked (but not necessarily executed!).

If you would rather check a group of templates or retrieve the name from the information state, regular expressions can be used for that purpose: `<checktemplates isregexpr="is.this.c"></checktemplates>`.

#### Method
Like in preconditions, also methods can be used in effects. They work in exactly the same sense, except they can be of any type and are not restricted to Boolean return types.

#### Behaviour
Designed for methods that steer agent behaviour. It has exactly the same construction as the methods for effects mentioned above.

#### Initial Effects
Initial effects are the same as normal effects, only these are executed one single time for the first checking of templates. This is convenient for instantiating the information state or Java classes.

Tag: `<initeffects></initeffects>`

See `effects` for attributes.

***

## Database
There is support for setting up a PostgreSQL database. You can download PostgreSQL at https://www.postgresql.org/. Follow the instructions to set up a database.

Once you have setup Postgres, you can configure the `flipper.properties` in your [resource folder](https://github.com/hmi-utwente/Flipper-2.0/blob/graaljs-flipper/src/main/resources) to contain the information for connection to the database. Be sure to use a safe password when using a remote server. The database currently has two main purposes:

* Information State Persistence: If Flipper throws an error or the information state is corrupt, it will revert back to the information state stored in the database
* User Persistence: Store persistent user information in interactions

An example for using a database can be found [here](https://github.com/hmi-utwente/Flipper-2.0/blob/master/src/main/resources/example/PersonDbExample.xml).

## JavaScript engine: Nashorn
The JDK support for the Nashorn Javascript engine is ending at some point. This is why we created an alternative, experimental version of Flipper using GraalJS. Its performance is about the same, but it uses Javascript up till ECMAScript 2020, instead of the regular Flipper, which is up to ECMAScript 5.1. You can find that one [here](https://github.com/hmi-utwente/Flipper-2.0/tree/graaljs-flipper).