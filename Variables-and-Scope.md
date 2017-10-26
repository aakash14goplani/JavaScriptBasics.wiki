In this article we will talk about difference between the variables and the scope of variables in JavaScript and Java.   

In Java, we have 3 types of variables:   
1. **Local Variables:** declared inside the method.
2. **Instance Variables:** declared inside the class but outside the method. It is not declared as static.
3. **Class Variables:** instance variable declared as static is class variable

Example:

```java
class VariableDemo {
   double instanceVariable;
   int static classVariable;
   
   public void someMethod() {
      String localVariable;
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