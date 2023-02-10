# Class: ForbiddenError

Custom error denoting the user has insufficient privileges (HTTP 403)

## Hierarchy

- [`HttpError`](../wiki/HttpError)

  ↳ **`ForbiddenError`**

## Table of contents

### Constructors

- [constructor](../wiki/ForbiddenError#constructor)

### Properties

- [externalMessage](../wiki/ForbiddenError#externalmessage)
- [json](../wiki/ForbiddenError#json)
- [message](../wiki/ForbiddenError#message)
- [name](../wiki/ForbiddenError#name)
- [response](../wiki/ForbiddenError#response)
- [stack](../wiki/ForbiddenError#stack)
- [statusCode](../wiki/ForbiddenError#statuscode)

## Constructors

### constructor

• **new ForbiddenError**(`message`, `externalMessage?`)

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
