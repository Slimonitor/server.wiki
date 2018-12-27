# REST API

Slimonitor server offers JSON REST API. Request `Content-Type` header should be `application/json` and contain JSON data in body.

## `POST: /host/register`

DESCRIPTION: Registers the host on server

ARGUMENTS:

`{name: string, cpuInfo: object}`

RESPONSE:

`{error: bool, message: string}`

`message` contains hostId for further requests when `error` is `false`

## `POST: /host/data`

DESCRIPTION: Send host data

ARGUMENTS:

`{type: string, timestamp: integer, data: array}`

`type` is one of: `[hostHeath]`

`data` contains array of various message objects

RESPONSE:

`{error: bool, message: string}`