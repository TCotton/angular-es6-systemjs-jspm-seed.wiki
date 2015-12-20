For maintenance reasons, it is important to only use a third-party library unless it is absolutely vital to do so.

The following libraries are included in the initial bundle:

### JavaScript:

1. [lodash](https://lodash.com/) - a library of higher-order helper functions. It is also possible to include individual library features, rather than the entire codebase.
2. [Moment.js](http://momentjs.com/) - Parse, validate, manipulate, and display dates in JavaScript,
3. [ng-describe](https://github.com/kensho/ng-describe) - Convenient BDD specs for Angular. Using ng-describe will the remove the necessity for including a lot of boilerplate code when writing tests in An4. gular
4. [angular-formly](http://angular-formly.com/#/) - The Angular Form API is very good for small to medium complexity forms, but becomes cumbersome when building numerous or complex forms. Angular-formly assists by reducing the standard boilerpl5. ate code
5. [Modernizr](https://modernizr.com/) - a feature detection library that can be used for JS, HTML or CSS. The initial configuration can be found in the root of the project in modernizr-config.json. The Modernizr file is that constructed after using the command line, 'npm run modernizr' -> 'modernizr -c modernizr-config.json -d ./src/js/vendor/modernizr.js'

### Angular-extras
1. [angular-aria](https://docs.angularjs.org/api/ngAria) - including this file into the build will result in code in the view automatically altered, allowing the inclusion of accessibility-friendly code