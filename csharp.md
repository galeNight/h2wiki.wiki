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
class somthing
{
 public int add(int num1,int num2){return num1+num2}
 public int add(int num1,int num2,int num3){return num1+num2+num3}
 public float add(float num1,float num2){return num1+num2}
 public string add(string value1,string value2){return value + " "+ value2}
}
//Method Overloading means creating multiple methods in a class with the same names but different signatures(Parameters)
//It permits a class, struct, or interface to declare multiple methods with the same name with unique signatures.

somthing objSomthing = new somthing();
Console.WriteLine("Add with two int parameter :" + objSomthing.Add(3, 2));
Console.WriteLine("Add with three int parameter :" + objSomthing.Add(3, 2, 8));
Console.WriteLine("Add with two float parameter :" + objSomthing.Add(3 f, 22 f));
Console.WriteLine("Add with two string parameter :" + objSomthing.Add("hello", "world"));
Console.ReadLine();

//In the above example, you can see four methods with the same name, but the type of parameters or several parameters is different.
//So when you call Add(4,5), the compiler automatically calls the method, which has two integer parameters. 
//On the other hand, when you call Add(“hello”,”world”), the compiler calls the method, which has two string parameters. 
//So basically, in method overloading compiler checks, which method should be called at the compilation time.

//lamda
private static double gange(double a,double b) => a * b;
//this is a lambda with is typically this sektion () => 
//it a methode to write a methode quickly and with only one instruktion with implicit return

```
Decoupling
Decoupling also knows as Dependency Injection (DI)teknik to reduce dependencies between object in object-oriented programing

what is Decoupling?

it is a methode to reduce dirict Dependency  between object in the application by making the appilictian more flexible eayser to manetain and
eayser to test. Decoupling is achieved by introducing an abstraction layer between objects so that they do not need to know about the concrete implementations of their dependencies.

why use Decoupling

* easier to modify and extend code becuse changes in class do not necessarily affect other classes
* improves testability and easier to replace  a dependency with mock or stub during testing
* promotes code reuse and makes it easier to share function between different parts of and application
