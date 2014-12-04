## query

### query#filed()

```js
/**
 * set filed
 * 
 * @param {String} field name
 * @param {Boolean} not escape field (default: false)
 * @param {String} as field name (default: '')
 * @param {Boolean} not escape as field (default: false)
 *
 * if there are multiple field, you can use the following method:
 *   (field, [field, notEscapeField, asField, notEscapeAsFiled], ...)
 *
 * example:
 *   field('a') -> SELECT `a` ...
 *   field(['COUNT(`a`)', true, 'count']) -> SELECT COUNT(`a`) AS `count` ...
 *   field('a', ['COUNT(`b`)', true, 'count', true]) -> SELECT `a`, COUNT(`b`) AS count ...
 */
```

### query#field()

```js
/**
 * set where
 * 
 * logic group (Array):
 *   @param {Object} logic group or condition group
 *   @param {Object} logic group or condition group
 *   ...
 *   @param {String} logci type (default: AND)
 *
 * condition group (Object):
 *   @param {Key-Value} condition
 *   @param {Key-Value} condition
 *   ...
 *   @param {Key-Value} condition
 *
 * condition {Key-Value}:
 *   @key {String} field name
 *   @value {String} field value
 *   @value {String} judging relation
 *   @value {Boolean} not escape key field 
 *   @value {Boolean} not escape value field
 *
 * the arguments of this function is like: (logic group, condition group, logic group, ...., logic type)
 * the arguments list is logic group
 *
 * especially, if the arguments.length = 1, and the type of first argument is String,
 * then the first argument will be the final where condition
 *
 * maybe you can see the usage of this function is very complicated, but when you really use it,
 * you can see it's simple and powerful, hope you can like it... (^-^)
 *
 * example:
 *   where({a: 1}) -> WHERE `a` = 1 ...
 *   where({a: [1, '>']}) -> WHERE `a` > 1 ...
 *   where({a: ['DAYOFWEEK(1)', '=', false, true]}) -> WHERE `a` = DAYOFWEEK(1) ...
 *   where({a: 1, b: 1}) -> WHERE `a` = 1 AND `b` = 1 ...
 *   where({a: 1, b: 1}, {c: 1}) -> WHERE (`a` = 1 AND `b` = 1) AND (`c` = 1) ...
 *   where({a: 1, b: 1}, {c: 1}, 'OR') -> WHERE (`a` = 1 AND `b` = 1) OR (`c` = 1) ...
 *   where([{a: 1}, [{b: 2}, {c: [3, '<']}, 'OR']], {d: 4, e: ['DAYOFWEEK(5)', '=', false, true]}, 'OR') ->
 *     WHERE (`a` = 1 AND (`b` = 2 OR `c` < 3)) OR (`d` = 4 AND `e` = DAYOFWEEK(5)) ...
 *   where('a = 1') -> WHERE a = 1 ...
 */
```

### query#order()

```js
/**
 * set order
 * 
 * @param {String} field name
 * @param {String} order type (default: ASC)
 * @param {Boolean} not escape field (default: false)
 *
 * if there are multiple order condition, you can use the following method:
 *   ([field name, order type, notEscapeField], [field name, order type, notEscapeField], ...)
 *
 * @example:
 *   order('a') -> ORDER BY `a` ASC ...
 *   order('COUNT(`a`)', 'DESC', true) -> ORDER BY COUNT(`a`) DESC ...
 *   order(['a'], ['COUNT(`b`)', 'DESC', true]) -> ORDER BY `a` ASC, COUNT(`b`) DESC ...
 */
```