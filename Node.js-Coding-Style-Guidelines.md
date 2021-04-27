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



