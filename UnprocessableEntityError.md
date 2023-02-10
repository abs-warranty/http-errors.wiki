# Class: UnprocessableEntityError

Custom error denoting an unprocessable entity

## Hierarchy

- [`HttpError`](../wiki/HttpError)

  ↳ **`UnprocessableEntityError`**

## Table of contents

### Constructors

- [constructor](../wiki/UnprocessableEntityError#constructor)

### Properties

- [externalMessage](../wiki/UnprocessableEntityError#externalmessage)
- [json](../wiki/UnprocessableEntityError#json)
- [message](../wiki/UnprocessableEntityError#message)
- [name](../wiki/UnprocessableEntityError#name)
- [response](../wiki/UnprocessableEntityError#response)
- [stack](../wiki/UnprocessableEntityError#stack)
- [statusCode](../wiki/UnprocessableEntityError#statuscode)

## Constructors

### constructor

• **new UnprocessableEntityError**(`message`, `externalMessage?`)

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
