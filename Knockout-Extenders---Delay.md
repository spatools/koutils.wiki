Allow a delayed update of extended observable and an immediate control of value.

#### Samples

###### Initialisation
```javascript
var myDelayedObservable = ko.observable().extend({ delay: 100 });
```

###### Control javascript value
```javascript
myDelayedObservable.immediate("myNewValue");
// myDelayedObservable is notified after 100 ms
```

#### Options

###### value
* **type:** number
* **required**

Notification delay in milliseconds.