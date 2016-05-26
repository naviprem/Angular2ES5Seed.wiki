
(For complete sample code refer '[routes](https://github.com/naviprem/Angular2ES5Seed/tree/routes)' branch of this repo)

In this example, ListComponent is configured as a default route on AppComponent.

####app.component.js
Define the 'RouteConfig' on AppComponent and set 'useAsDefault' to true.
```
var ng = {
    core : require("@angular/core"),
    router : require("@angular/router-deprecated")
};


var ListComponent = require('../list/list.component.js');

    var AppComponent =
        ng.core.Class({
            constructor: function() {}
        });

AppComponent.annotations = [
    new ng.core.Component({
        selector: 'my-app',
        template: require('./app.component.html'),
        directives : [ng.router.ROUTER_DIRECTIVES]
    }),
    new ng.router.RouteConfig([
        {
            path: '/list',
            name: 'List',
            component: ListComponent,
            useAsDefault: true
        }
    ])
]
module.exports = AppComponent;
```

####app.component.html
Add 'router-outlet' directive to the app.component.html.
```
<router-outlet></router-outlet>
```

####main.js
Bootstrap AppComponent with 'ng.router.ROUTER_PROVIDERS'.
```
var ng = {
    platformBrowserDynamic : require("@angular/platform-browser-dynamic"),
    router : require("@angular/router-deprecated")
};

var AppComponent = require('./app/app.component.js');
var HeaderComponent = require('./header/header.component.js');

document.addEventListener('DOMContentLoaded', function() {
    ng.platformBrowserDynamic.bootstrap(AppComponent, [ng.router.ROUTER_PROVIDERS]);
});
```

####index.html
Finally, do not forget to add 'base' tag to index.html
```
<head>
    <base href="/">
    <title>Angular2 ES5</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
</head>

<body>
<my-app>Loading...</my-app>
</body>

</html>
```
