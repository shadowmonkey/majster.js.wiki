To configure your shared configuration you can use _app.define_

Usage:

`app.set('$sample', function() { /* some internal functionality */ return { internal : function(data) {} } }());`

`app.define('$sample', function($sample) { sample.internal('test'); });`

