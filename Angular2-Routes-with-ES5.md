Simple routing:

In this example we have 2 components,

1. AppComponent
2. ListComponent

###app.component.js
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
        directives : [ng.router.ROUTER_DIRECTIVES],
        providers : [ng.router.ROUTER_PROVIDERS]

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

###app.component.html
```
<router-outlet></router-outlet>
```

