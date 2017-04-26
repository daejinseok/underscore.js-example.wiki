## _.findLastIndex(array, predicate, [context]) 

```javascript
var users = [{'id': 1, 'name': 'Bob', 'last': 'Brown'},
             {'id': 2, 'name': 'Ted', 'last': 'White'},
             {'id': 3, 'name': 'Frank', 'last': 'James'},
             {'id': 4, 'name': 'Ted', 'last': 'Jones'}];

_.findLastIndex(users, { name: 'Ted' });
=> 3
```

## rest(array, [index]) 
> Aliases: tail, drop 

```javascript
_.rest([5, 4, 3, 2, 1]);
=> [4, 3, 2, 1]

_.rest([5, 4, 3, 2, 1], 2);
=> [3, 2, 1]

_.rest([5, 4, 3, 2, 1], 3);
=> [2, 1]
```