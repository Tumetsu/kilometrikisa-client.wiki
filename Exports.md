# kilometrikisa-client

## Table of contents

### Namespaces

- [&lt;internal\&gt;](../wiki/%3Cinternal%3E)

### Enumerations

- [KilometrikisaErrorCode](../wiki/KilometrikisaErrorCode)

### Classes

- [KilometrikisaError](../wiki/KilometrikisaError)

### Functions

- [getTeamStatistics](../wiki/Exports#getteamstatistics-1)
- [kilometrikisaSession](../wiki/Exports#kilometrikisasession-1)

## Functions

### getTeamStatistics

▸ **getTeamStatistics**(`teamSlug`): `Promise`<[`TeamStatistics`](../wiki/%3Cinternal%3E.TeamStatistics)\>

Fetch team statistics from Kilometrikisa. Does not need authentication.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `teamSlug` | `string` | The name of the team in "slugified" format. You can pick the value from team page url on the kilometrikisa website. |

#### Returns

`Promise`<[`TeamStatistics`](../wiki/%3Cinternal%3E.TeamStatistics)\>

#### Defined in

[statistics/statistics.ts:15](https://github.com/Tumetsu/kilometrikisa-client/blob/62b45f5/src/statistics/statistics.ts#L15)

___

### kilometrikisaSession

▸ **kilometrikisaSession**(`credentials`): `Promise`<[`KilometrikisaSession`](../wiki/%3Cinternal%3E.KilometrikisaSession)\>

Get a client class with API-methods to access Kilometrikisa features which require authentication with user account.
You can authenticate either with username and password or with token and sessionId.

For general once-off use and first time login you have to use username and password login. For subsequent use you
can use session credentials if you save those to database etc. once authenticated. This way you can skip the
Kilometrikisa login flow as long as your session credentials are still valid.

#### Parameters

| Name | Type |
| :------ | :------ |
| `credentials` | [`LoginCredentials`](../wiki/%3Cinternal%3E.LoginCredentials) \| [`SessionCredentials`](../wiki/%3Cinternal%3E.SessionCredentials) |

#### Returns

`Promise`<[`KilometrikisaSession`](../wiki/%3Cinternal%3E.KilometrikisaSession)\>

#### Defined in

[index.ts:18](https://github.com/Tumetsu/kilometrikisa-client/blob/62b45f5/src/index.ts#L18)
