Advanced REST Client application is separated from Google Chrome and it doesn't share session with the browser. Because of that you cannot log in to a web service from the Chrome and use the same cookie to authenticate the request. However, ARC has it's own session management system that you can use to authenticate the call.

## Cookies in ARC

In ARC's Web session menu you can choose to manage cookies or to log in into a web service. First option allows you to create, edit or delete cookies manually. This cookies are to be used with your request to an endpoint. 
You can also log in into a web service using internal Chrome browser. Session created in this browser is shared with the application so the cookies are applied to the request if the request URL matches cookie domain and path.
