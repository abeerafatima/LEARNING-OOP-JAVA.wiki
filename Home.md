## what is class in java?
*  A class, in the context of Java, are templates that are used to create objects, and to define object data types and methods. Core properties include the data types and methods that may be used by the object. All class objects should have the basic class properties. Classes are categories, and objects are items within each category.

The above example is a class tree, and the string is the class data type. A class declaration is made up of the following parts:

  1)  Modifiers
  2)  Class name
  3)  Keywords
  4)  Class body within curly brackets {}

 ##  * local & class variable:

	 A **local variable** is a variable in a method. It's scope is limited to the scope of the two parenthesis around it. {}

Example:

public void someMethod () {

    int localVariable1 = 5;

    if (...) { 
        int localVariable2 = 7;
    }
}

**class variable**

this variable belongs to whole class and local variable varies in scope and value.Class variables are variables declared with in a class, outside any method, with the static keyword.

## constructer:

 Constructor in java is a special type of method that is used to initialize the object.

Java constructor is invoked at the time of object creation. It constructs the values i.e. provides data for the object that is why it is known as constructor.

**Rules for creating java constructor**

There are basically two rules defined for the constructor.

   1) Constructor name must be same as its class name
   2) Constructor must have no explicit return type
## Getter $ setter:
'getters' is a term for a method that gets the value of a variable. a setter sets the value. That's really all there is to it.

Of course you can write applications without them, but you may not want to. The idea is that you don't want all your variables to be public, because then anyone can update them without you knowing. getters and setters are used to control access.Therefore any class that wants to access the variables should access them through these getter and setter.

## Access Modifiers in java:

There are two types of modifiers in java: access modifiers and non-access modifiers.

The access modifiers in java specifies accessibility (scope) of a data member, method, constructor or class.

There are 4 types of java access modifiers:

  **1) private**
   **2) default**
   **3) protected**
   **4) public**

There are many non-access modifiers such as static, abstract, synchronized, native, volatile, transient etc. 

Here, we will learn access modifiers.

**1) private access modifier:**

The private access modifier is accessible only within class.


**2) default access modifier:**

If you don't use any modifier, it is treated as default bydefault. The default modifier is accessible only within package

**3) protected access modifier:**

The protected access modifier is accessible within package and outside the package but through inheritance only.

**4) public access modifier:**

The public access modifier is accessible everywhere. It has the widest scope among all other modifiers.

The protected access modifier can be applied on the data member, method and constructor. It can't be applied on the class. 
