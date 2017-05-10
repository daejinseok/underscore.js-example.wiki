## _.reduce(list, iteratee, [memo], [context]) 
> Aliases: inject, foldl

```javascript

// 1. 가장흔한 리듀스로 합구하기.
_.reduce([1, 2, 3], (memo, num) => memo + num, 0);
=> 6

// 2. 맵과 유사하게 활용 ( 가독성을 위해 map를 사용하자 )
// _.map([1, 2, 3], r => r*5)
_.reduce([1, 2, 3], (t, r) => {
  t.push(r*5);
  return t; }, []);
=> [5, 10, 15]

// 3. 맵으로 할 수 없는 데이터 변경
var notmap = _.reduce([1, 2, 3], (t, r) => {
  _.each(_.range(r), r => t.push(r));
  return t; }, []);

JSON.stringify(notmap)
=> "[0,0,1,0,1,2]"

```