ARC elements uses common `navigate` custom event to communicate to the app that the user request navigation to a screen.

The only required parameter of the event is `base` property which is handler by the application. Any other property set to the `detail` object depends on the route.

For example, to navigate to a request object the element has to send following event

```javascript
let event = new CustomEvent('navigate', {
  detail: {
    base: 'request',
    type: 'saved',
    id: 'requestId'
  },
  bubbles: true
});
someNode.dispatchEvent(event);
```

This event is handled by the main application and opens the request workspace screen if it wasn't opened at the time of sending the event. Application checks if the request has been already opened in a tab and if it was then it activates the tab. Otherwise it creates new tab with restored request.

## List of navigation bases

### `request`

Requests to navigate to saved request object

#### Detail's properties

- `base` `{String}` - Always `request`
- `type` `{String}` - Either `saved` or `history`
- `id` `{string}` - Request datastore ID. Can be obtained by querying the datastore for available requests

### `default`

Requests a default route. It opens latest request in a request panel.

#### Detail's properties

- `base` `{String}` - Always `default`

### `history`

Requests to open history list screen

#### Detail's properties

- `base` `{String}` - Always `history`

### `saved`

Requests to open saved requests list screen

#### Detail's properties

- `base` `{String}` - Always `saved`

### `settings`

Requests to open application settings screen

#### Detail's properties

- `base` `{String}` - Always `settings`

### `socket`

Requests to open socket connection screen

#### Detail's properties

- `base` `{String}` - Always `socket`

### `about`

Requests to open about application screen

#### Detail's properties

- `base` `{String}` - Always `about`


### `project`

Requests to open application legacy project details screen. Legacy project is a list of request associated together within a project.

#### Detail's properties

- `base` `{String}` - Always `project`
- `id` `{String}` - Project datastore ID

### `drive`

Requests to open Google Drive file browser.

#### Detail's properties

- `base` `{String}` - Always `drive`

### `cookie-manager`

Requests to open cookie manage screen.

#### Detail's properties

- `base` `{String}` - Always `cookie-manager`

### `api-console`

Requests to open api-console to display REST API documentation based on RAML.

#### Detail's properties

- `base` `{String}` - Always `api-console`
- `id` `{String}` - Datastore ID of saved REST API data.