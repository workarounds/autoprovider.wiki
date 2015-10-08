### @Table
* Models written by the user which need a generated table in the sqlite database need to be annotated with this annotation. 
* The model should have public modifier and a default empty public constructor.
* Optional argument of name can be given. If name is not specified the class name of the model will be converted to camel case and used.
* Two models cannot have the same name.
* For each model with this annotation the following classes will be generated:
  * ModelSelector
  * ModelValues
  * ModelTable