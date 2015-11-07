# 1 Source Files
## 1.1 Do not use wild card Imports
1.1.1 When importing, list all classes imported, and do not use wild card modifiers  
 
    import java.awt.*; //do not do this. This clutters your local namespace
    import java.awt.Panel; //List out everything like this
    import java.awt.Graphics;
    import java.awt.Canvas;

## 1.2 One Top level Declaration
1.2.1 Each class has its own file

    SomeClass.class
    Myclass.class
    Myclass.class //Don't do this!!! You can't have overloaded classes

## 1.3 Use this order for class members

    private const variable0 = 0; //constant variables
    private static variable1; //static variables first
    protected variable2; //instance variables
    class1(); //constructors
    public int method1(); //methods

#2 Formating
##2.1 No Line-Wrapping

    donotdoThis (this will never be appropriate so never do this because you are being told right 
    now that this is not good formating practice);

##2.2 Use Braces With if, else, while, do, and for Statements
2.2.1 This will help to define the beginning and the end of statements

    if (x == true)
    {
      doThis();
    } 

##2.3 Each Time a New Block is Opened, Add an Indent of Two Spaces
2.3.1 You should indent before adding each layer of your logic

    if (x == true)
    {
      doThis(); //this indent is here to show that it only happens when the condition is met
    } 

##2.4 One Statement Per Line
2.4.1 A statement is a line with a ";" at the end

    thisIsGood();
    this() is() bad()

##2.5 The Colummn Limit is 100
2.5.1 You should have 100 or less characters per line

    If (characters > 100) {//then start a new line fool!}

##2.6 Use a Blank Line Between Consecutive Members of a Class
2.6.1 Separate each member for better readability

    Public int method ()
    {
      return 3;
    }
    //This is the space
    Private double number1 = 5;

##2.7 Use a Blank Line to Separate Statements Logically Into Groups
2.7.1 Combine things like initializing same type of variables into one

    Static int staticVariable = 9; 
    //This space separates static and instance variables in the intialization 
    int nonStaticVariable = 14;

##2.8 One Variable Per Declaration
2.8.1 Helps readability by separating variables

    int variable; //good
    int variable, variable2, variable3 ; //bad

##2.9 Block comment style

    /*This is block comment style
    Use it when writing long comments
    Like when you are describing a method before coding it */

#3 Naming

##3.1 Package Names All in Lowercase
3.1.1 Stuff from libraries are packages

    something.something.somethingelse

##3.2 Class Name Written in UpperCamelCase

    ThisClassName.class

##3.3 Method Name Written in lowerCamelCase

    moveForward();

##3.4 Constants are ALL_CAPS with underscores
3.4.1 Constants are values that do not change

    const int FULL_MOTOR_POWER = 7;
#4 Javadoc

##4.1 Classes

    // import statements

    /**
     * @author      Firstname Lastname <address @ example.com>
     * @version     1.6                 (current version number of program)
     * @since       2010-03-31          (the version of the package this class was first added to)
    */
    public class Test {
        // class body
    }

##4.2 Methods

     /**
     * Short one line description.                           (1)
     * <p>
     * Longer description. If there were any, it would be    [2]
     * here.
     * <p>
     * And even more explanations to follow in consecutive
     * paragraphs separated by HTML paragraph breaks.
     *
     * @param  variable Description text text text.          (3)
     * @return Description text text text.
     */
    public int methodName (...) {
         // method body with a return statement
    }
##4.2 Variables

    /**
    * Description of the variable here.
    */
    private int debug = 0;
