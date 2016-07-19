If you have some global functions which should be called before framework you can call _app.init_ with non argument function.

Usage:

`app.init(function() { /* hey! I want to set init some external libraries! */ });`