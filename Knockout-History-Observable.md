Custom observable with history methods.

### Samples

##### Initialisation
```javascript
define(["koutils/observable"], function (observable) {
   // ...
   var myHistory = observable.history("/");
   // ...
});
```

##### Usage
```javascript

myHistory("/path");
myHistory("/path/to");

// so
myHistory(); // === "/path/to"

myHistory.back();
myHistory(); // === "/path"

myHistory.next();
myHistory(); // === "/path/to"

myHistory.reset("/");
myHistory(); // === "/"

myHistory.back();
myHistory(); // === "/"
```

### Object properties
History Observable is basically an observable extend by following properties.

###### canGoBack
**type:** KnockoutComputed<boolean>  
Specify if history contains entries before the selected one.

###### canGoNext
**type:** KnockoutComputed<boolean>  
Specify if history contains entries after the selected one.

###### selectedIndex
** type:** KnockoutObservable<number>
Allow to get and set current history selected index.

###### latestValues
** type:** KnockoutObservableArray<any>
Allow to get history values as array.

### Object methods

###### back()
**return:** any | current value after navigation.  
Allow to navigate to previous value.

###### next()
**return:** any | current value after navigation.  
Allow to navigate to next value.

###### replace(value)
**value:** any | new value to replace current by.  
Replace current value by given one without storing old value in memory.

###### reset([value])
**value:** any | optional | new value to set.  
Allow to reset history.



