### Introduction

KoUtils have to be used with an AMD library like require.js. We think that AMD Loading is a necessary thing in modern javascript application developpement, that's why we are providing KoUtils as an AMD optimized library.

We are thinking at providing a built version in next releases.

### Configure require.js or almond

```javascript
// app/main.js
require.config({
    paths: {
        knockout: 'path/to/knockout',
        underscore: 'path/to/underscore',
        koutils: 'path/to/koutils'
    }
});
```

### Use any KoUtils modules in your view models

```javascript
// app/viewmodel1.js
define(["koutils/changetracker"], function(changeTracker) {
    var obs = ko.observable(),
        tracker = new changeTracker(obs);

    tracker.hasChanges(); // false

    obs("newValue");

    tracker.hasChanges(); // true
});
```
