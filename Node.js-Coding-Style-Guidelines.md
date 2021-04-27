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
# Use lowerCamelCase for variables, properties and function names
_Right_
```

```
_Wrong_
```
```
