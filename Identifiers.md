Javascript allows the same name for arguments, variables and function declaration. The following code are perfectly valid.

```javascript
var x = function(x) {
  function x() {
    x = 20;
  }
  return x;
}

var b = x(20); // b is a function now
```

The criterial is here:

1. in compile time, the arguments add identifier names into scope first. Then variable declarator and function declaration add identifier names second. If the same name already exists, it's OK.

2. in runtime, before the function running, arguments are assigned first by the caller, then if there are any function declarations, the corresponding function objects are created and assigned to the arguments or variables with the same name. Finally, all unassigned arguments and variables are assigned to undefined.


