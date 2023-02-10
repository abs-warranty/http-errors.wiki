# Class: UnauthorizedError

Custom error denoting the user is not authorized (HTTP 401)

## Hierarchy

- [`HttpError`](../wiki/HttpError)

  ↳ **`UnauthorizedError`**

## Table of contents

### Constructors

- [constructor](../wiki/UnauthorizedError#constructor)

### Properties

- [externalMessage](../wiki/UnauthorizedError#externalmessage)
- [json](../wiki/UnauthorizedError#json)
- [message](../wiki/UnauthorizedError#message)
- [name](../wiki/UnauthorizedError#name)
- [response](../wiki/UnauthorizedError#response)
- [stack](../wiki/UnauthorizedError#stack)
- [statusCode](../wiki/UnauthorizedError#statuscode)

## Constructors

### constructor

• **new UnauthorizedError**(`message`, `externalMessage?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `string` |
| `externalMessage?` | `string` \| `boolean` |

#### Overrides

[HttpError](../wiki/HttpError).[constructor](../wiki/HttpError#constructor)

## Properties

### externalMessage

• **externalMessage**: `string` \| ``false``

#### Inherited from

[HttpError](../wiki/HttpError).[externalMessage](../wiki/HttpError#externalmessage)

___

### json

• **json**: { `error`: `string` ; `statusCode`: `number`  } \| { `error`: `string` ; `message`: `string` \| ``false`` ; `statusCode`: `number`  }

#### Inherited from

[HttpError](../wiki/HttpError).[json](../wiki/HttpError#json)

___

### message

• **message**: `string`

#### Inherited from

[HttpError](../wiki/HttpError).[message](../wiki/HttpError#message)

___

### name

• **name**: `string`

#### Inherited from

[HttpError](../wiki/HttpError).[name](../wiki/HttpError#name)

___

### response

• **response**: `string`

#### Inherited from

[HttpError](../wiki/HttpError).[response](../wiki/HttpError#response)

___

### stack

• `Optional` **stack**: `string`

#### Inherited from

[HttpError](../wiki/HttpError).[stack](../wiki/HttpError#stack)

___

### statusCode

• **statusCode**: `number`

#### Inherited from

[HttpError](../wiki/HttpError).[statusCode](../wiki/HttpError#statuscode)
