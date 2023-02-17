# Class: HttpError

[http-errors](../wiki/http-errors).HttpError

Generic HTTP errors have JSON message and status

## Hierarchy

- `Error`

  ↳ **`HttpError`**

  ↳↳ [`BadRequestError`](../wiki/http-errors.BadRequestError)

  ↳↳ [`UnauthorizedError`](../wiki/http-errors.UnauthorizedError)

  ↳↳ [`ForbiddenError`](../wiki/http-errors.ForbiddenError)

  ↳↳ [`NotFoundError`](../wiki/http-errors.NotFoundError)

  ↳↳ [`NotAllowedError`](../wiki/http-errors.NotAllowedError)

  ↳↳ [`ConflictError`](../wiki/http-errors.ConflictError)

  ↳↳ [`IAmATeapotError`](../wiki/http-errors.IAmATeapotError)

  ↳↳ [`EnhanceYourCalmError`](../wiki/http-errors.EnhanceYourCalmError)

  ↳↳ [`UnprocessableEntityError`](../wiki/http-errors.UnprocessableEntityError)

  ↳↳ [`InternalServerError`](../wiki/http-errors.InternalServerError)

## Table of contents

### Constructors

- [constructor](../wiki/http-errors.HttpError#constructor)

### Properties

- [externalMessage](../wiki/http-errors.HttpError#externalmessage)
- [json](../wiki/http-errors.HttpError#json)
- [message](../wiki/http-errors.HttpError#message)
- [name](../wiki/http-errors.HttpError#name)
- [response](../wiki/http-errors.HttpError#response)
- [stack](../wiki/http-errors.HttpError#stack)
- [statusCode](../wiki/http-errors.HttpError#statuscode)
- [prepareStackTrace](../wiki/http-errors.HttpError#preparestacktrace)
- [stackTraceLimit](../wiki/http-errors.HttpError#stacktracelimit)

### Methods

- [captureStackTrace](../wiki/http-errors.HttpError#capturestacktrace)

## Constructors

### constructor

• **new HttpError**(`statusCode`, `message`, `externalMessage?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `statusCode` | `number` |
| `message` | `string` |
| `externalMessage?` | `string` \| `boolean` |

#### Overrides

Error.constructor

## Properties

### externalMessage

• **externalMessage**: `string` \| ``false``

___

### json

• **json**: { `error`: `string` ; `statusCode`: `number`  } \| { `error`: `string` ; `message`: `string` \| ``false`` ; `statusCode`: `number`  }

___

### message

• **message**: `string`

#### Inherited from

Error.message

___

### name

• **name**: `string`

#### Inherited from

Error.name

___

### response

• **response**: `string`

___

### stack

• `Optional` **stack**: `string`

#### Inherited from

Error.stack

___

### statusCode

• **statusCode**: `number`

___

### prepareStackTrace

▪ `Static` `Optional` **prepareStackTrace**: (`err`: `Error`, `stackTraces`: `CallSite`[]) => `any`

#### Type declaration

▸ (`err`, `stackTraces`): `any`

Optional override for formatting stack traces

**`See`**

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

##### Parameters

| Name | Type |
| :------ | :------ |
| `err` | `Error` |
| `stackTraces` | `CallSite`[] |

##### Returns

`any`

#### Inherited from

Error.prepareStackTrace

___

### stackTraceLimit

▪ `Static` **stackTraceLimit**: `number`

#### Inherited from

Error.stackTraceLimit

## Methods

### captureStackTrace

▸ `Static` **captureStackTrace**(`targetObject`, `constructorOpt?`): `void`

Create .stack property on a target object

#### Parameters

| Name | Type |
| :------ | :------ |
| `targetObject` | `object` |
| `constructorOpt?` | `Function` |

#### Returns

`void`

#### Inherited from

Error.captureStackTrace
