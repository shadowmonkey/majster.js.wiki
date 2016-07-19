To define new widget we use _app.controller_ with 3 arguments:

1. name of the widgets (string - no restrictions)
2. params to inject (array of strings)
3. function controlled widget with arguments

Usage:

`app.controller('widgetName', ['$element', '$data'], function($element, $data) { 
/* some functionality */
});`

Restricted names:
* app-scan

