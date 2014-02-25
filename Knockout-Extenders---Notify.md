Allow customization of knockout notification for observable and observable arrays.
By default, knockout check if values are primitives and equals (_==_).

#### Samples

###### Update if reference equal
Knockout notify only if oldValue === newValue.

```javascript
var myObjectObservable = ko.observable().extend({ notify: 'reference' });

myObjectObservable(myObj1); // notify
myObjectObservable(myObj1); // do not notify
myObjectObservable(myObj2); // notify
```

###### Always update
Knockout notify even if values are equals.

```javascript
var myObservable = ko.observable().extend({ notify: 'always' });

myObservable(1); // notify
myObservable(1); // notify
myObservable(2); // do not notify
```

###### Manual update
Knockout never notify automatically.

```javascript
var myObservable = ko.observable().extend({ notify: 'manual' });

myObservable(1); // do not notify
myObservable(2); // do not notify
myObservable(3); // do not notify
myObservable.notifySubscribers(3); // notify
```

###### Custom
Knockout notify even if values are equals.

```javascript
function myCustomEquality(obj1, obj2) {
    return (obj1.id === obj2.id) && (obj1.name === obj2.name);
}

var myObservable = ko.observable().extend({ notify: myCustomEquality });

myObservable({ id: 1, name: 'test' }); // notify
myObservable({ id: 1, name: 'test2' }); // notify
myObservable({ id: 1, name: 'test2' }); // do not notify
```