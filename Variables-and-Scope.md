In this article we will talk about difference between the variables and the scope of variables in JavaScript and Java.   

In Java, we have 3 types of variables:   
1. **Local Variables:** declared inside the method.
2. **Instance Variables:** declared inside the class but outside the method. It is not declared as static.
3. **Class Variables:** instance variable declared as static is class variable

Example:

```java
public class VariableDemo {
    double instanceVariable;
    static int classVariable;
   
    public void someMethod() {
        String localVariable = "3";
        System.out.println("localVariable: " + localVariable); // outputs 3
    }
    
    public void someOtherMethod() {
        System.out.println("localVariable: " + localVariable); // throws error as localVariable is local to function someMethod() and it cannot be accessed by someOtherMethod()
        System.out.println("instanceVariable: " + instanceVariable); // outputs 0.0 accessible as instance variables are global in nature
        System.out.println("classVariable: " + classVariable); // // outputs 0 accessible as class variables are global in nature
    }
    
    public static void main(String[] args) {
        VariableDemo referenceVariable = new VariableDemo();
        referenceVariable.someMethod();
        System.out.println("someOtherMethod: ");
        referenceVariable.someOtherMethod();
    }
}
```

Whereas in JavaScript, we have 2 types of variables:
1. **Local Variables:** variable is declared inside block or function. It is accessible within the function or block only.
2. **Global Variables:** variable declared outside the function or declared with window object (if the host environment is browser) is known as global variable.

Example:

```javascript
var globalVariable; //or let globalVariable;

function someMethod() {
   var localVariable; // or let localVariable;
}
```

