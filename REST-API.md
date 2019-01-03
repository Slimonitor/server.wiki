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

DESCRIPTION: Sends host messages

ARGUMENTS:

`{hostId: string, messages: array of Message}`

`hostId` is id received from `/host/register`

`messages` array of [https://github.com/Slimonitor/server/wiki/Message](Messages) containing host's and services' updates

RESPONSE:

`{error: bool, message: string}`