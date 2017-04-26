## _.compose(*functions) 

```javascript
var greet    = function(name){ return "hi: " + name; };
var exclaim  = function(statement){ return statement.toUpperCase() + "!"; };

var welcome = _.compose(greet, exclaim);

welcome('moe');
=> 'hi: MOE!'
```