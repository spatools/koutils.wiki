SPA Tools integrate underscore methods in KnockoutJS observable arrays and allow integration in any other subscribable object (observable, computed).

### Introduction

You must load koutils underscore module at least once to integrate it into Knockout's observable arrays.

```javascript
define(["koutils/underscore"], function(underscore) { });
```

```javascript
var myObservableArray = ko.observableArray([
    { productId: 1, title: 'My Product 1', price: 10, quantity: 1 },
    { productId: 2, title: 'My Product 2', price: 15.5, quantity: 4 },
    { productId: 3, title: 'My Product 3', price: 7.25, quantity: 1 }
]);
```

### Use of underscore method in knockout environment

```javascript
var totalArticles = myObservableArray.sum(function(obj) { return obj.quantity; });
// totalArticles === 6

var filtered = myObservableArray.filter(function(obj) { return obj.price >= 10 });
// filtered === [ { productId: 1, ... }, { productId: 2, ... } ]
```

### Create a computed value from an underscore method

```javascript
var totalArticles = myObservableArray._sum(function(obj) { return obj.quantity; });
// totalArticles() === 6

var filtered = myObservableArray._filter(function(obj) { return obj.price >= 10 });
// filtered() === [ { productId: 1, ... }, { productId: 2, ... } ]
```
or directly in binding handler
```html
<select data-bind="options: myObservableArray._map(function(p) { return p.title; })"></select>
```

### Integrate in a subscribable

```javascript
define(["koutils/underscore"], function(underscore) {
    var myComputed = ko.computed(function() { return _.union(array1, array2); });
    underscore.addToSubscribable(myComputed);

    var filtered = myComputed.filter(function(obj) { /* ... */ });
});
```

### Funny Scenario
```javascript
define(["koutils/underscore"], function(underscore) {
    var myComputed = myObservableArray._map(function(obj) { return obj.title; });
    underscore.addToSubscribable(myComputed);

    var filtered = myComputed._filter(function(obj) { /* ... */ });

    // when myObservableArray value change, both myComputed and filtered value will be updated !!
});
```