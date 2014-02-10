## scope
https://github.com/angular/angular.js/wiki/Understanding-Scopes
## DI, $provide
https://github.com/angular/angular.js/wiki/Understanding-Dependency-Injection
## $injector
To get 'the' injector, i.e. `$injector`:
```
var $injector = angular.element('html').injector();
```
'html' is just an example, it can be any element inside of your ng-app as there is only one injector.
Note if not using jQuery, you will need to use the DOM element instead:
```
var elem = document.getElementsByTagName('html')
var $injector = angular.element(elem).injector();
```
Or if you are using Chrome, `$0` is the element you selected interactively:
```
var $injector = angular.element($0).injector();
```
Through $injector, one can get any services (built-in or not):
```
var $rootScope = $injector.get('$rootScope');
var myService = $injector.get('myService');
```
and invoke things like:
```
$injector.invoke(function ($rootScope) { console.log($rootScope.foo); });
$injector.invoke(["$rootScope", function ($rootScope) { console.log($rootScope.foo); }]);
```
`$templateCache` is just a special cache, one can use `$cacheFactor` for one's own caching purposes.
```
$injector.get("$cacheFactor").get("templates") === $injector.get("$templateCache")
```