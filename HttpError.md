# Class: HttpError

Generic HTTP errors have JSON message and status

## Hierarchy

- `Error`

  ↳ **`HttpError`**

  ↳↳ [`BadRequestError`](../wiki/BadRequestError)

  ↳↳ [`UnauthorizedError`](../wiki/UnauthorizedError)

  ↳↳ [`ForbiddenError`](../wiki/ForbiddenError)

  ↳↳ [`NotFoundError`](../wiki/NotFoundError)

  ↳↳ [`NotAllowedError`](../wiki/NotAllowedError)

  ↳↳ [`ConflictError`](../wiki/ConflictError)

  ↳↳ [`IAmATeapotError`](../wiki/IAmATeapotError)

  ↳↳ [`EnhanceYourCalmError`](../wiki/EnhanceYourCalmError)

  ↳↳ [`UnprocessableEntityError`](../wiki/UnprocessableEntityError)

  ↳↳ [`InternalServerError`](../wiki/InternalServerError)

## Table of contents

### Constructors

- [constructor](../wiki/HttpError#constructor)

### Properties

- [externalMessage](../wiki/HttpError#externalmessage)
- [json](../wiki/HttpError#json)
- [message](../wiki/HttpError#message)
- [name](../wiki/HttpError#name)
- [response](../wiki/HttpError#response)
- [stack](../wiki/HttpError#stack)
- [statusCode](../wiki/HttpError#statuscode)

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
