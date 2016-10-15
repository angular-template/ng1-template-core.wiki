## Installation
```sh
bower uninstall --save ng1-template-core
bower install --save ng1-template-core
typings install
```

## 1.2.0

### Route path is optional
When defining a routed component using the `@Page` decorator, the route path is now optional. If not specified, it defaults to use the same path as that specified in the `templateUrl`.

For example, if the `templateUrl` value is:
```typescript
templateUrl: 'dashboard/customers/premium/premium.html'
```

the route path is calculated from the directory portion of the `templateUrl` value:
```typescript
path: '/dashboard/customers/premium'
```

### `templateUrl` property can specify placeholders
When declaring a component using the `@Page` or `@Component` decorators, the `templateUrl` property can contain placeholder values that will be replaced at runtime.

Placeholders are specified in the form `<% placeholder %>`.

|Placeholder|Replaced with|
|-----------|-------------|
|default|[selector name]/[selector name].html|
|name|Selector name|
|camelCaseName|Selector name in camel-case|
|kebabCaseName|Selector name in kebab-case|

For example, the following component declaration:
```typescript
@Component({
    selector: 'header-band',
    templateUrl: 'components/general/<% default %>'
})
```

will assign the `templateUrl` value as `components/general/header-band/header-band.html`.

## 1.1.0
Added support for the `@Page` decorator to support routed components.

> Note: This update needs to be used in conjunction with the [1.4.0 update](https://github.com/angular-template/ng1-template-gulp/wiki/Release-Notes#140) of the `ng1-template-gulp` package.

### Impact on existing code
*This is a breaking change*. This update will break all existing components that specify a route. To fix, simply change the decorator names from `@Component` to `@Page`. Non-routed components do not require any changes.

## 1.0.0
First stable version.

This version updates the layout registration decorator `@Layout` to use a convention-based default template URL.

If the layout name is of the form `<name>-layout`, then the default template URL will be `layouts/<name>/<name>.html`.
For all other names, the default template URL will be `layouts/<full name>/<full name>.html`.

### Impact on existing code
There is no impact on existing code.
If you are following the conventions mentioned above, then you can choose to skip the template URL when declaring layouts.

## 1.0.0-beta029
This version adds some more features on top of those added in 1.0.0-beta026.

A new decorator `@route.multiple` has been added that allows multiple route parameters and query string values to mapped to a single object-literal property on a page component.

So, assuming you have a page component with the following `@Component` decorator:
```typescript
@Component({
    selector: 'orders'
}, {
    path: '/orders/:customerId?page-size?sort',
    parent: 'my-layout'
})
```

You can map the `customerId` parameter and the `page-size` and `sort` query strings to a single property as follows:
```typescript
export class MyComponent implements ng.IComponentController {
    @route.multiple({
        customerId: 'string',
        '?page-size': 'int',
        '?sort': 'boolean'
    })
    public customerId: {
        customerId: string;
        pageSize: number;
        sort: boolean;
    };
}
```

* You can decorate multiple properties with `@route.multiple` decorators with different combinations of route parameters and query strings.
* When specifying query strings in the `@route.multiple` decorator, prefix each query string name with '?' to indicate it is a query string.
* Allowed data types are `string`, `int`, `float` and `boolean`.

### Impact on existing code
There is no impact. If you are already using the `@route.param` and `@route.query` decorators, you can choose to refactor them to use `@route.multiple` if it makes sense for your scenarios.

## 1.0.0-beta026
This version adds 2 new decorators that map route parameters and query string values to properties on the page component.

So, assuming you have a page component with the following `@Component` decorator:
```typescript
@Component({
    selector: 'orders'
}, {
    path: '/orders/:customerId?page-size?sort',
    parent: 'my-layout'
})
```

Prior to this version, you would write code like this to read the `customerId` parameter and `page-size` and `sort` query strings:
```typescript
export class MyComponent implements ng.IComponentController {
    @resolver(['$stateParams'])
    public resolveCustomerId($stateParams: ng.ui.IStateParamService): string {
        return $stateParams['customerId'];
    }

    @resolved
    public customerId: string;

    @resolver(['$stateParams'])
    public resolvePageSize($stateParams: ng.ui.IStateParamService): number {
        let p: string = $stateParams['page-size'];
        return parseInt(p);
    }

    @resolved
    public pageSize: number;

    @resolver(['$stateParams'])
    public resolveSort($stateParams: ng.ui.IStateParamService): boolean {
        let p: string = $stateParams['sort'];
        return Boolean(p.match(/(true|yes|y|1)/i));
    }

    @resolved
    public sort: boolean;
}
```

With this version, there are 2 new decorators meant specifically to resolve route parameters and query string values and handle basic data type conversions.
The above code becomes:
```typescript
export class MyComponent implements ng.IComponentController {
    @route.param()
    public customerId: string;

    @route.query('int', 'page-size')
    public pageSize: number;

    @route.query('boolean')
    public sort: boolean;
}
```

Both `@route.param` and `@route.query` decorators accept two optional parameters:

|Name|Type|Default|Description|
|----|----|-------|-----------|
|dataType|"string"\|"int"\|"float"\|"boolean"|"string"|Attempts to convert the data to the specified type. In the case of boolean, values of "true", "yes", "y" and "1" (all case-insensitive) denote true values.|
|name|string|undefined|By default, the property name will be taken as the name of the route parameter or query string key. However, if they are different, then you can specify the correct name/key with this parameter.|

### Impact on existing code
There is no impact. If you are already reading route parameters and query string values, you can refactor your code to use these two decorators.

