# 1 Source Files
## 1.1.0 Do not use wild card Imports
1.1.1 When importing, list all classes imported, and do not use wild card modifiers  
 
    import java.awt.*; //do not do this. This clutters your local namespace
    import java.awt.Panel; //List out everything like this
    import java.awt.Graphics;
    import java.awt.Canvas;

## 1.2.0 One Top level Declaration
1.2.1 Each class has its own file

    SomeClass.class
    Myclass.class
    Myclass.class //Dont do this!!! You can't have overloaded classes

## 1.3.0 Use a logical order to class members
1.3.1 Find an order for your members and keep it consistent throughout  
You can do this alphabetically or order of relevance or any other appropriate order thought up