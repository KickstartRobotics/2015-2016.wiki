#1 Source Files
## 1.1 Do not use wild card Imports
1.1.1 When importing list all classes imported and don’t use wild card modifiers  
 
    import java.awt.*; //don't do this, it clutters your local namespace
    import java.awt.Panel; //List out everything like this
    import java.awt.Graphics;
    import java.awt.Canvas;

## 1.2 One Top level Declaration
## 1.3 Use a logical order to class members