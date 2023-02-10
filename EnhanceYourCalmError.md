# Class: EnhanceYourCalmError

Custom error denoting the user must enhance their frickin' calm, maaaan. 🌿

## Hierarchy

- [`HttpError`](../wiki/HttpError)

  ↳ **`EnhanceYourCalmError`**

## Table of contents

### Constructors

- [constructor](../wiki/EnhanceYourCalmError#constructor)

### Properties

- [externalMessage](../wiki/EnhanceYourCalmError#externalmessage)
- [json](../wiki/EnhanceYourCalmError#json)
- [message](../wiki/EnhanceYourCalmError#message)
- [name](../wiki/EnhanceYourCalmError#name)
- [response](../wiki/EnhanceYourCalmError#response)
- [stack](../wiki/EnhanceYourCalmError#stack)
- [statusCode](../wiki/EnhanceYourCalmError#statuscode)

## Constructors

### constructor

• **new EnhanceYourCalmError**(`message`, `externalMessage?`)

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
