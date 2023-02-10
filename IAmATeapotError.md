# Class: IAmATeapotError

Custom error denoting that the machine really is actually a teapot 🍵

## Hierarchy

- [`HttpError`](../wiki/HttpError)

  ↳ **`IAmATeapotError`**

## Table of contents

### Constructors

- [constructor](../wiki/IAmATeapotError#constructor)

### Properties

- [externalMessage](../wiki/IAmATeapotError#externalmessage)
- [json](../wiki/IAmATeapotError#json)
- [message](../wiki/IAmATeapotError#message)
- [name](../wiki/IAmATeapotError#name)
- [response](../wiki/IAmATeapotError#response)
- [stack](../wiki/IAmATeapotError#stack)
- [statusCode](../wiki/IAmATeapotError#statuscode)

## Constructors

### constructor

• **new IAmATeapotError**(`message`, `externalMessage?`)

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
