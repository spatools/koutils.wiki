Allow customization of knockout notification for computed.
By default, knockout always notify computed which can create some issues in big scenarios.

#### Samples

###### Update if reference equal
Knockout notify only if oldValue === newValue.

```javascript
var myObjectComputed = ko.computed(...).extend({ cnotify: 'reference' });

myObjectComputed() === myObj1; // notify
myObjectComputed() === myObj1; // do not notify
myObjectComputed() === myObj2; // notify
```

###### Update if primitive equal
Knockout notify even if values are equals.

```javascript
var myComputed = ko.computed(...).extend({ cnotify: 'primitive' });

myComputed() === 1; // notify
myComputed() === 1; // do not notify
myComputed() === "1"; // notify
myComputed() === 2; // notify
```

###### Custom
Knockout notify even if values are equals.

```javascript
function myCustomEquality(obj1, obj2) {
    return (obj1.id === obj2.id) && (obj1.name === obj2.name);
}

var myComputed = ko.computed(...).extend({ notify: myCustomEquality });

myComputed() === { id: 1, name: 'test' }; // notify
myComputed() === { id: 1, name: 'test2' }; // notify
myComputed() === { id: 1, name: 'test2' }; // do not notify
```