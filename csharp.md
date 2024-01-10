```c#
//property
public string Name { get; set;}
//property can have the following access modifire public, private, proteced and internal
// a property is typically use to interact with a field that is private
private string name // field
publuc string Name // property this is a nother way to write a property
get{return name;}
set{name=value;}

// field 
private string name;
//a field can have the access modifire public, private,protected and internal
// typically a field is private and uses property to access it see example above

//class
class name()
//a class have the following access modifier access and name
//a classes access modifier are private, public, protected and internal

//constructor
public person(){}
// constructor is a object  whit a new operator
// a constructor uses to initializer, log, security and logic
// a standard constructor is somewhat like a metode with out a returntype and have a default value 0 when a object is created

//metode
public void person(){}
//a metode have the following access modifier, returntype and parameter
// the access modifier is how visible the metode is in the code.
// public accessible for all classes. private only accessible within the same class. 
//protected accessible within the same class of inheritance. internal accessible within its own assembly, but not from another assembly.
//returntype is what the method need to return from the code as output
// parameter is if the metode need a output or input  from other classes of in the same class

//interface
interface Ianimal //default interface is abstract and public
{
void animalsoumd();// interdace methode does not have a body and it cannot have a constructor
}
// a interface usess other classes by inheritance symbol :
// implementation of interface must override all it methode
// Interfaces can contain properties and methods, but not fields/variables

//override methodes
class animal
{
public void animalSound(){}
}
// when a class has a methode and another class has the same methode name and useing : to inheret from one class too another
// the parent class overrides the child class methode but by adding the key word virtual to parant class and override to all child class methode 
// you tell the program what need to be overrides and what not to

//overload
```
