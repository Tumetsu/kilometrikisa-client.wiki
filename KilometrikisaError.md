# Class: KilometrikisaError

Error class thrown by the client in different error cases.

## Hierarchy

- `Error`

  ↳ **`KilometrikisaError`**

## Table of contents

### Constructors

- [constructor](../wiki/KilometrikisaError#constructor-1)

### Properties

- [code](../wiki/KilometrikisaError#code-1)

## Constructors

### constructor

• **new KilometrikisaError**(`code`, `message`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `code` | [`KilometrikisaErrorCode`](../wiki/KilometrikisaErrorCode) |
| `message` | `string` |

#### Overrides

Error.constructor

#### Defined in

[utils/error-handling.ts:5](https://github.com/Tumetsu/kilometrikisa-client/blob/b5283ec/src/utils/error-handling.ts#L5)

## Properties

### code

• **code**: [`KilometrikisaErrorCode`](../wiki/KilometrikisaErrorCode)
