
# Use single quotes
_Right_
```
var foo = ‘bar’;
```

_Wrong_
```
var foo = “bar”;
```

# Opening braces go on the same line
_Right_
```
if (true) {
    console.log(‘winning’);
}
```
_Wrong_
```
if (true) 
{
    console.log(‘losing’);
}
```
_Right_
```
if (true) {
    console.log(‘winning’);
} else if (false) {
    console.log(‘this is good’);
} else {
    console.log(‘finally’);
}
```
_Wrong_
```
if (true)
{
    console.log(‘losing’);
}
else if (false)
{
    console.log(‘this is bad’);
}
else
{
    console.log(‘not good’);
}
```
# Declare one variable per var statement
_Right_
```
var keys = [‘foo’, ‘bar’];
var values = [23, 42];
var object = {};
```
_Wrong_
```
var keys = [‘foo’, ‘bar’],
values = [23, 42],
object = {},
key;
```
# Use lowerCamelCase for variables, properties and function names
_Right_
```
var adminUser = db.query(‘SELECT * FROM users …’);

```
_Wrong_
```
var admin_user = db.query(‘SELECT * FROM users …’);

```
# Use UpperCamelCase for class names
_Right_
```
function BankAccount() {
}
```
_Wrong_
```
function bank_Account() {
}
```
# Use UPPERCASE for Constants
_Right_
```
var SECOND = 1 * 1000;
function File() {
}
File.FULL_PERMISSIONS = 0777;
```
_Wrong_
```
const SECOND = 1 * 1000;
function File() {
}
File.fullPermissions = 0777;
```
# Object / Array creation
Use trailing commas and put short declarations on a single line. Only quote keys when your interpreter complains:

_Right_
```
var a = ['hello', 'world'];
var b = {
  good: 'code',
  'is generally': 'pretty',
};
```
_Wrong_
```
var a = [
  'hello', 'world'
];
var b = {"good": 'code'
        , is generally: 'pretty'
        };
```
# Use descriptive conditions
Any non-trivial conditions should be assigned to a descriptively named variable or function:

_Right_
```
var isValidPassword = password.length >= 4 && /^(?=.*\d).{4,}$/.test(password);
if (isValidPassword) {
  console.log('winning');
}
```
_Wrong_
```
if (password.length >= 4 && /^(?=.*\d).{4,}$/.test(password)) {
  console.log('losing');
}
```
# Return early from functions
To avoid deep nesting of if-statements, always return a function’s value as early as possible.

_Right_
```
function isPercentage(val) {
  if (val < 0) {
    return false;
  }
  if (val > 100) {
    return false;
  }
  return true;
}
```
_Wrong_
```
function isPercentage(val) {
  if (val >= 0) {
    if (val < 100) {
      return true;
    } else {
      return false;
    }
  } else {
    return false;
  }
}
```
# Use slashes for comments
Use slashes for both single line and multi line comments. Try to write comments that explain higher level mechanisms or clarify difficult segments of your code. Don’t use comments to restate trivial things.

_Right_
```
// 'ID_SOMETHING=VALUE' -> ['ID_SOMETHING=VALUE', 
// 'SOMETHING', 'VALUE']
var matches = item.match(/ID_([^\n]+)=([^\n]+)/));
// This function has a nasty side effect where a failure to 
// increment a redis counter used for statistics will 
// cause an exception. This needs to be fixed in a later iteration.
function loadUser(id, cb) {
  // ...
}
var isSessionValid = (session.expires < Date.now());
if (isSessionValid) {
  // ...
}
```

_Wrong_
```
// Execute a regex
var matches = item.match(/ID_([^\n]+)=([^\n]+)/);
// Usage: loadUser(5, function() { ... })
function loadUser(id, cb) {
  // ...
}
// Check if the session is valid
var isSessionValid = (session.expires < Date.now());
// If the session is valid
if (isSessionValid) {
  // ...
}
```
# Nested Closures
Use closures, but don't nest them. Otherwise your code will become
a mess

_Right_
```
setTimeout(function() {
 client.connect(afterConnect);
}, 1000);
function afterConnect() {
 console.log('winning');
}
```
_Wrong_
```
setTimeout(function() {
 client.connect(function() {
 console.log('losing');
 });
}, 1000);
```