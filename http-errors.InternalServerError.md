# Class: InternalServerError

[http-errors](../wiki/http-errors).InternalServerError

Custom error denoting an internal server error (HTTP 500)

## Hierarchy

- [`HttpError`](../wiki/http-errors.HttpError)

  ↳ **`InternalServerError`**

## Table of contents

### Constructors

- [constructor](../wiki/http-errors.InternalServerError#constructor)

### Properties

- [externalMessage](../wiki/http-errors.InternalServerError#externalmessage)
- [json](../wiki/http-errors.InternalServerError#json)
- [message](../wiki/http-errors.InternalServerError#message)
- [name](../wiki/http-errors.InternalServerError#name)
- [response](../wiki/http-errors.InternalServerError#response)
- [stack](../wiki/http-errors.InternalServerError#stack)
- [statusCode](../wiki/http-errors.InternalServerError#statuscode)
- [prepareStackTrace](../wiki/http-errors.InternalServerError#preparestacktrace)
- [stackTraceLimit](../wiki/http-errors.InternalServerError#stacktracelimit)

### Methods

- [captureStackTrace](../wiki/http-errors.InternalServerError#capturestacktrace)

## Constructors

### constructor

• **new InternalServerError**(`message`, `externalMessage?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `string` |
| `externalMessage?` | `string` \| `boolean` |

#### Overrides

[HttpError](../wiki/http-errors.HttpError).[constructor](../wiki/http-errors.HttpError#constructor)

## Properties

### externalMessage

• **externalMessage**: `string` \| ``false``

#### Inherited from

[HttpError](../wiki/http-errors.HttpError).[externalMessage](../wiki/http-errors.HttpError#externalmessage)

___

### json

• **json**: { `error`: `string` ; `statusCode`: `number`  } \| { `error`: `string` ; `message`: `string` \| ``false`` ; `statusCode`: `number`  }

#### Inherited from

[HttpError](../wiki/http-errors.HttpError).[json](../wiki/http-errors.HttpError#json)

___

### message

• **message**: `string`

#### Inherited from

[HttpError](../wiki/http-errors.HttpError).[message](../wiki/http-errors.HttpError#message)

___

### name

• **name**: `string`

#### Inherited from

[HttpError](../wiki/http-errors.HttpError).[name](../wiki/http-errors.HttpError#name)

___

### response

• **response**: `string`

#### Inherited from

[HttpError](../wiki/http-errors.HttpError).[response](../wiki/http-errors.HttpError#response)

___

### stack

• `Optional` **stack**: `string`

#### Inherited from

[HttpError](../wiki/http-errors.HttpError).[stack](../wiki/http-errors.HttpError#stack)

___

### statusCode

• **statusCode**: `number`

#### Inherited from

[HttpError](../wiki/http-errors.HttpError).[statusCode](../wiki/http-errors.HttpError#statuscode)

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

[HttpError](../wiki/http-errors.HttpError).[prepareStackTrace](../wiki/http-errors.HttpError#preparestacktrace)

___

### stackTraceLimit

▪ `Static` **stackTraceLimit**: `number`

#### Inherited from

[HttpError](../wiki/http-errors.HttpError).[stackTraceLimit](../wiki/http-errors.HttpError#stacktracelimit)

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

[HttpError](../wiki/http-errors.HttpError).[captureStackTrace](../wiki/http-errors.HttpError#capturestacktrace)
