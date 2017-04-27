## isEqual(object, other) 

```javascript
var stooge = {name: 'moe', luckyNumbers: [13, 27, 34]};
var clone  = {name: 'moe', luckyNumbers: [13, 27, 34]};

stooge == clone;
=> false

_.isEqual(stooge, clone);
=> true
```

## _.extend(destination, *sources)

```javascript
_.extend({name: 'moe'}, {age: 50});
=> {name: 'moe', age: 50}
```