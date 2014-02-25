KoUtils contains some KnockoutJS extenders to help create complex scenarios.

### Delay

[cthrottle](https://github.com/spatools/koutils/wiki/Knockout-Extenders---CThrottle)
Computed version of _[throttle](http://knockoutjs.com/documentation/throttle-extender.html)_.

[delay](https://github.com/spatools/koutils/wiki/Knockout-Extenders---Delay)
Allow a delayed update of extended observable and an immediate control of value.

### Observable notification

In knockout, observable and computed notify their subscribers anytime the value changed. This can cause many problems in big dependencies scenarios. The following extenders help customize the notification system of knockout.

[notify](https://github.com/spatools/koutils/wiki/Knockout-Extenders---Notify)
Allow customization of knockout notification for observable and observable arrays.

[cnotify](https://github.com/spatools/koutils/wiki/Knockout-Extenders---CNotify)
Allow customization of knockout notification for computed.