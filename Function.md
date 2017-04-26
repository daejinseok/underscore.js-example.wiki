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