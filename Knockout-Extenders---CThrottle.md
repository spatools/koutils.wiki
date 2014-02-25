Computed version of _[throttle](http://knockoutjs.com/documentation/throttle-extender.html)_.

#### Samples

```javascript
var myObservable = ko.observable().extend({ cthrottle: 100 });
```

#### Options

###### value
* **type:** number
* **required**

Number of milliseconds to wait before notifying update.