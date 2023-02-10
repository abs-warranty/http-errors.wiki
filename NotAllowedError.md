# Class: NotAllowedError

Custom error denoting the method used is not allowed for this endpoint (HTTP 405)

## Hierarchy

- [`HttpError`](../wiki/HttpError)

  ↳ **`NotAllowedError`**

## Table of contents

### Constructors

- [constructor](../wiki/NotAllowedError#constructor)

### Properties

- [externalMessage](../wiki/NotAllowedError#externalmessage)
- [json](../wiki/NotAllowedError#json)
- [message](../wiki/NotAllowedError#message)
- [name](../wiki/NotAllowedError#name)
- [response](../wiki/NotAllowedError#response)
- [stack](../wiki/NotAllowedError#stack)
- [statusCode](../wiki/NotAllowedError#statuscode)

## Constructors

### constructor

• **new NotAllowedError**(`message`, `externalMessage?`)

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
