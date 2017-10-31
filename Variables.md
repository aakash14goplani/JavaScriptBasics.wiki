There is no data type associated with the variables in JavaScript,   
```javascript 
var a = "abc";
/*In Java we have:
int/float/string/boolean a = someValue_as_per_dataType;
*/
``` 
can be reassigned from String value to Number or Boolean at very next line   
```javascript 
a = 2;
a = false;
/*
In Java, we will get compile time error when we reassign the same variable with value other than the supported value by that data type. e.g. 
int a = 2;
a = "abc"; //compilation error
*/
```   

Another concept that comes to mind when we talk about variables is **hoisting** : variable declarations (and declarations in general) are processed before any code is executed, declaring a variable anywhere in the code is equivalent to declaring it at the top. This also means that a variable can appear to be used before it's declared. This behavior is called "hoisting", as it appears that the variable declaration is moved to the top of the function or global code.  
```javascript
bla = 2;
var bla;
// ...

// is implicitly understood as:

var bla;
bla = 2; 
```   

it is recommended to always declare variables at the top of their scope (the top of global code and the top of function code) so it's clear which variables are function scoped (local) and which are resolved on the scope chain.   


It's important to point out that the hoisting will affect the variable declaration, but not its value's initialization. The value will be indeed assigned when the assignment statement is reached:


```javascript
function do_something() {
  console.log(bar); // undefined
  var bar = 111;
  console.log(bar); // 111
}

// is implicitly understood as: 
function do_something() {
  var bar;
  console.log(bar); // undefined
  bar = 111;
  console.log(bar); // 111
}
```