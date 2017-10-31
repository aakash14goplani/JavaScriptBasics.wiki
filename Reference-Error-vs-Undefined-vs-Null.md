**Uncaught ReferenceError: name is not defined**
```javascript
var myFunction = function () {
  var name2 = 'abc';
  console.log(name2); // abc
};
// Uncaught ReferenceError: name2 is not defined
console.log(name2);
```   


**Undefined**
```javascript
var name2;
var myFunction = function () {
  var name2 = 'abc';
  console.log(name2); // abc
};
// Undefined
console.log(name2);
```