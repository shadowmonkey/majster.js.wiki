To share common functionality between widgets we use __app.set__ with two arguments: name of the shared functionality and non-argument object or json. You can override existed definitions. Shared functionallity can be injected into widgets and tasks.

Usage: 

`app.set('$time', { current : new Date() })`

Restricted names:
* $element
* $data

Predefined names:
* $notify
* $websocket
* $interval
* $delay
* $form
* $session
* $local



