**Comparing date with string**

`var date = new Date("1999/12/31);`
`date == "1999/12/31";`

gives false value because toString() of Date object returns date as "Fri Dec 31 1999 00:00:00 GMT-0800"

In order to compare date with String, we need to write a custom function that returns date in the acceptable format.
Eg:

``function dateYMD(date){`
   `return date.getFullYear() + '/' + (date.getMonth() + 1) + '/' + date.getDate();`
`}`

`var today = new Date("1999/12/31");`

`"1999/12/31" == dateYMD(today);`
```
**Rules to follow if semiColons are omitted.**

* Semi-colons are automatically inserted by the javascript engine before a }, at the end of line,or at the end of a block.
* Semi-colons should be inserted depending on the context of code/expression in next line.
   Eg: var x
       a = b
       (f())

The above code gets converted to 
var x;
a = b(f()); // which is wrong and prone to error.

Semicolons should be inserted always if next line starts with one of 5 operators - '(','[','/','+','-'
1. ( will be interpreted as beginning of an expression
``var x;``
``a = b(f());``
2. [ will be considered as start of array notation
``var x``
``a = b``
``['a','b','c'].forEach(function(){console.log("hello");});``
The above code will be interpreted as
``var x``
``a = b['a','b','c'].forEach(function(){console.log("hello");})``
3. / will be considered as division operator
``a = b``
``/Error/i.test(str) && fail();``
This will be interpreted as
``a = b/Error/i.test(str) && fail();``

/Error/i is regular expression used to test string 'str'.

Also when big self invoking functions are defined in seperate files and semi-colons are not inserted.
Eg: file1.js
   `(function(){// blah blah code})()`
   file2.js
`(function(){// blah blah code})()`

When both files are used together, the functions will be interpreted by js engine as follows
`(function(){// blah blah code})()(function(){// blah blah code})()` 
which is error prone.

**_Hence it is always safe to start self invoking functions with semi-colon_**
`;(function(){// blah blah code})()`

* Never put a newline before return,throw,break,continue statements or ++,--
* Semi-colons are never inserted in a for loop or as empty statements in a loop
function someFunc(){while(true)} // parse error. ; should be inserted after while statement.