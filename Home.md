## **Abstract Class **
***
* if we want to use abstract class it must be extended. 
* We cannot create object of abstract class. 
* We can make public constructor of abstract class.
* If we inherit the abstract the class we can instantiate all the properties of abstract class other wise abstract class cannot be instantiated.
* Abstract method contain contains method signature.
* We use abstraction to hide the details and show only functionality.


**Example Demo**

 ``abstract class Bike

{

          Bike()

              {

                System.out.println("bike is created");

              }

   abstract void run();

   void changeGear()

      {

       System.out.println("gear changed"); 

       }

 }


 class Honda extends Bike{

 void run()

   {

    System.out.println("running safely..");

   }

 }

 class TestAbstraction2{

 public static void main(String args[])

  {

  Bike obj = new Honda();

  obj.run();

  obj.changeGear();

 }

}


##  Interface Class  


* An interface does not contain any constructor.
* Interface is a collection of abstract methods.
* Any field in interface must be static and final.
* Interface is not extended by class, it is implemented by class.
* Interface can extend multiple interfaces.

### **Example Demo**

`interface Printable{
void print();
}

interface Showable{
void show();
}

class A7 implements Printable,Showable{

public void print(){System.out.println("Hello");}

public void show(){System.out.println("Welcome");}

public static void main(String args[]){

A7 obj = new A7();

obj.print();

obj.show();

 }
}


`


 