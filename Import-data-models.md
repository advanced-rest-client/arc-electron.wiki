# Data models in Advanced REST Client

This section describes data models used in Advanced REST Client. You can use this reference to generate ARC import file automatically.

Note, when restoring data to the data store all properties starting with underscore (`_`) are dropped.

Keys (the `key` property) are used to override existing data. Unless otherwise stated, all keys are optional. When key is not provided a new object is created.

## Data export model

Used to import data to ARC in a batch request.

```json
{
  "createdAt": "2019-02-02T21:58:25.467Z",
  "version": "13.0.0-alpha.3",
  "kind": "ARC#AllDataExport",
  "requests": ["SavedRequest"],
  "projects": ["Project"],
  "history": ["HistoryRequest"],
  "websocket-url-history": ["UrlHistory"],
  "url-history": ["UrlHistory"],
  "variables": ["Variable"],
  "auth-data": ["Auth"],
  "cookies": ["Cookie"]
}
```
Required properties: `createdAt`, `version`, `kind`.

- **createdAt** - ISO date string of export time
- **version** - ARC version at export time
- **kind** - Identifies data format. Export data object always has value `ARC#AllDataExport`

All other properties are optional.

## Request

Base model for request objects.

```json
{
  "key": "11013905-9b5a-49d9-adc8-f76ec3ead2f1",
  "kind": "ARC#RequestData",
  "updated": 1545502958053,
  "created": 1545363890469,
  "headers": "Content-Type: application/json\nContent-Length: 2",
  "method": "POST",
  "payload": "{}",
  "url": "https://www.domain.com/customers",
}
```

Required properties: `url`, `method`, `kind`.

- **key** - Datastore identifier. Note, ARC uses reviews when storing data. The import object always override latest review it the key already exists. Also, this property is available from ARC version 11. If not set an new key is generated. This may produce duplicates.
- **kind** - Identifies data structure.
- **updated**, **created** - Timestamps of updated and created time.
- **headers** - HTTP headers string
- **method** - HTTP method string
- **payload** - Message string. File data is not processed at this time.
- **url** - Request URL

## SavedRequest

Inherits from `Request`. A request that is stored in a project or saved without a project.

```json
{
  "type": "saved",
  "name": "My request",
  "description": "My description",
  "projects": ["e8a8a416-7c1c-4856-b5f2-80be62bef3c9"],
  "requestActions": ["RequestAction"],
  "responseActions": ["ResponseAction"]
}
```

Required properties: `type`, `name`.

- **type** - Saved for a request stored in a datastor or in a project
- **name** - Name of the request
- **description** - Request description.
- **projects** - A list of project keys. The request is associated with the project when importing.

## HistoryRequest

Inherits from `Request`. A request that is stored as a history item.

```json
{
  "type": "history",
  "kind": "ARC#HistoryData"
}
```

Required properties: `type`, `kind`.

- **type** - History for a history data.

## Project

Project model. Associates requests in a group.

```json
{
  "kind": "ARC#ProjectData",
  "key": "274229f0-0098-4366-b841-2ac1f90a152c",
  "updated": 1549144167207,
  "created": 1538186000038,
  "requests": ["02ddc292-3987-43ec-b5cb-77fc4c5fbf5e"],
  "name": "Project name",
  "order": 0,
  "description": "My description"
}
```
Required properties: `name`, `kind`.

- **name** - Name of the project
- **key** - Associates requests with a project. SavedRequest uses this to find a project.
- **description** - Project description.
- **updated**, **created** - Timestamps of updated and created time.
- **requests** - List of requests keys that belongs to this project
- **order** - Position of the project. Default to 0.

## RequestAction

An action to be taken before the request occur. Currently only variables setup is possible.

```json
{
  "variables": [{
    "variable": "AnypointToken",
    "action": "store-variable",
    "value": "unused",
    "enabled": true
  }]
}
```

- **variables.variable** - Name of the variable to update
- **variables.action** - `store-variable` to save value in the datastor or `assign-variable` to store variable in memory only. In memory always override stored values.
- **variables.value** - New value
- **variables.enabled** - Whether or not the action is enabled

## ResponseAction

Describes an action to be performed after the request.

```json
{
  "source": "response.url.hash.access_token",
  "action": "store-variable",
  "destination": "AnypointToken",
  "enabled": true,
  "conditions": [{
    "source": "response.status",
    "operator": "equal",
    "condition": "200",
    "enabled": true
  }]
}
```

- **source** - See https://github.com/advanced-rest-client/arc-electron/wiki/Request-actions#defining-source-of-the-data
- **action** - `store-variable` to save value in the datastor or `assign-variable` to store variable in memory only. In memory always override stored values.
- **destination** - Name of the variable to update
- **enabled** - Whether or not the action is enabled

## UrlHistory

URL history entry (used for autofill).

```json
{
 "cnt": 10,
 "time": 1548836696443,
 "key": "http://domain.com:5243/api",
 "kind": "ARC#UrlHistoryData"
}
```

Required properties: `cnt`, `key`, `kind`.

- **cnt** - The number of times the URL was used in the app
- **time** - Timestamp of last use
- **key** - Datastore key but also the URL
- **kind** - `ARC#UrlHistoryData`

## Variable

Represents a variable. Environments are created dynamically from the list of variables.

```json
{
 "variable": "VariableName",
 "value": "Variable value",
 "enabled": true,
 "environment": "default",
 "key": "02e7246e-23ff-4ece-b5b1-e53756771a27",
 "kind": "ARC#Variable"
}
```

Required properties: `variable`, `value` (even if it's empty), `kind`.

- **variable** - Variable name. Has the same requirements as JavaScript variables (no spaces, special characters and cannot start with a number)
- **value** - Value of the variable
- **enabled** - Boolean value. Missing value means it's enabled. Only `false` disables the variable.
- **environment** - Name of the environment. `Default` when not set.

## Auth

Base class for authorization data stored in application history. This data is later used to populate authorization dialog when 401 response is returned and it uses supported authentication scheme.

```json
{
  "key": "basic/https%3A%2F%2Fapi.domain.com%2Fpath%2Fv1%2F",
  "kind": "ARC#AuthData"
}
```

- **key** - first part represents authentication scheme (currently only `basic` and `ntlm`) and second part id url encoded request URL

## AuthBasic

Inherits from `Auth`

```json
{
  "hash": "YTpi",
  "username": "a",
  "password": "b"
}
```

- **hash** - Base64 value of `username:password`
- **username** - User name
- **password** - User password

## AuthNtlm

Inherits from `Auth`

```json
{
  "domain": "my-domain",
  "username": "a",
  "password": "b"
}
```

- **domain** - Authorization domain
- **username** - User name
- **password** - User password

## Cookie

Cookie represents the same model as Chromium Cookie. During import cookies are stored in a separate session window (ARC main window do not have access to this cookies) and when making a request cookies are restored.

```json
{
  "domain": ".github.com",
  "hostOnly": false,
  "httpOnly": true,
  "name": "logged_in",
  "path": "/",
  "secure": true,
  "session": false,
  "value": "yes",
  "expires": 2166330170372.276,
  "kind": "ARC#Cookie"
}
```