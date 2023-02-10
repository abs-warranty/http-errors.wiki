# Class: InternalServerError

Custom error denoting an internal server error (HTTP 500)

## Hierarchy

- [`HttpError`](../wiki/HttpError)

  ↳ **`InternalServerError`**

## Table of contents

### Constructors

- [constructor](../wiki/InternalServerError#constructor)

### Properties

- [externalMessage](../wiki/InternalServerError#externalmessage)
- [json](../wiki/InternalServerError#json)
- [message](../wiki/InternalServerError#message)
- [name](../wiki/InternalServerError#name)
- [response](../wiki/InternalServerError#response)
- [stack](../wiki/InternalServerError#stack)
- [statusCode](../wiki/InternalServerError#statuscode)

## Constructors

### constructor

• **new InternalServerError**(`message`, `externalMessage?`)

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
