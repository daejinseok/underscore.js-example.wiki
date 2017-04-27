## _.compose(*functions) 

```javascript
var greet    = function(name){ return "hi: " + name; };
var exclaim  = function(statement){ return statement.toUpperCase() + "!"; };

var welcome = _.compose(greet, exclaim);

welcome('moe');
=> 'hi: MOE!'
```

## _.negate(predicate)

```javascript
var isFalsy = _.negate(Boolean);

_.find([-2, -1, 0, 1, 2], isFalsy);
=> 0
```

## _.partial(function, *arguments)

```javascript
var subtract = function(a, b) { return b - a; };
sub5 = _.partial(subtract, 5);
sub5(20);
=> 15

// Using a placeholder
subFrom20 = _.partial(subtract, _, 20);
subFrom20(5);
=> 15
```