## Final
* applicable for class, method, variable
* variable: becomes constant
* class: becomes non extendable
* method: can not be overridden
You can not change ref for a final variable. But you can change the value of a property of a final object. Normally method used inside constructor, declared as final.

## Immutable
For final you can not change ref but for immutable you can not change value. All wrapper classes are immutable.
* Class must be final
* instance variable must be private
* no setter method
* parameterised constructor to set value of the properties
* deep copy inside constructor
* get must return a copy of instance variable