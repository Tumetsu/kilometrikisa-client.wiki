# Class: KilometrikisaSession

## Table of contents

### Constructors

- [constructor](../wiki/KilometrikisaSession#constructor-1)

### Accessors

- [sessionCredentials](../wiki/KilometrikisaSession#sessioncredentials-1)

### Methods

- [getTeamMemberStatistics](../wiki/KilometrikisaSession#getteammemberstatistics-1)
- [getUserContestLogEntries](../wiki/KilometrikisaSession#getusercontestlogentries-1)
- [isSessionValid](../wiki/KilometrikisaSession#issessionvalid-1)
- [logout](../wiki/KilometrikisaSession#logout-1)
- [updateContestLog](../wiki/KilometrikisaSession#updatecontestlog-1)

## Constructors

### constructor

• **new KilometrikisaSession**(`_credentials`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `_credentials` | [`SessionCredentials`](../wiki/SessionCredentials) |

#### Defined in

[index.ts:46](https://github.com/Tumetsu/kilometrikisa-client/blob/9734559/src/index.ts#L46)

## Accessors

### sessionCredentials

• `get` **sessionCredentials**(): [`SessionCredentials`](../wiki/SessionCredentials)

Valid session credentials for later use or persisting to database.

#### Returns

[`SessionCredentials`](../wiki/SessionCredentials)

#### Defined in

[index.ts:99](https://github.com/Tumetsu/kilometrikisa-client/blob/9734559/src/index.ts#L99)

## Methods

### getTeamMemberStatistics

▸ **getTeamMemberStatistics**(`teamSlug`, `contestSlug`): `Promise`<{ `distanceStatistics`: [`TeamMemberDistanceStatistics`](../wiki/TeamMemberDistanceStatistics)[] ; `timeStatistics`: [`TeamMemberTimeStatistics`](../wiki/TeamMemberTimeStatistics)[]  }\>

Fetch statistics of team members belonging to some kilometrikisa team.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `teamSlug` | `string` | The name of the team in "slugified" format. You can pick the value from team page url on the kilometrikisa website. |
| `contestSlug` | `string` | The name of the contest in "slugified" format. You can pick the value from team page url on the kilometrikisa website when logged in. |

#### Returns

`Promise`<{ `distanceStatistics`: [`TeamMemberDistanceStatistics`](../wiki/TeamMemberDistanceStatistics)[] ; `timeStatistics`: [`TeamMemberTimeStatistics`](../wiki/TeamMemberTimeStatistics)[]  }\>

#### Defined in

[index.ts:53](https://github.com/Tumetsu/kilometrikisa-client/blob/9734559/src/index.ts#L53)

___

### getUserContestLogEntries

▸ **getUserContestLogEntries**(`contestId`, `year`): `Promise`<{ `date`: `string` ; `distance`: `number`  }[]\>

Return daily logged data for the user in specified contest in specified year.
Note that there seems to be a bug in Kilometrikisa service. If new contest has been created but not started
yet, even though we specify different year and contestId, this API will return "0" results for each day.
TODO: Investigate this issue again when the next contest starts.

#### Parameters

| Name | Type |
| :------ | :------ |
| `contestId` | `string` |
| `year` | `number` |

#### Returns

`Promise`<{ `date`: `string` ; `distance`: `number`  }[]\>

#### Defined in

[index.ts:66](https://github.com/Tumetsu/kilometrikisa-client/blob/9734559/src/index.ts#L66)

___

### isSessionValid

▸ **isSessionValid**(): `Promise`<`boolean`\>

Check if the given token and session id are still valid.

#### Returns

`Promise`<`boolean`\>

#### Defined in

[index.ts:84](https://github.com/Tumetsu/kilometrikisa-client/blob/9734559/src/index.ts#L84)

___

### logout

▸ **logout**(): `Promise`<`void`\>

Log out of the Kilometrikisa. Ends session and invalidates the `SessionCredential`. Further requests
require new login with username and password.

#### Returns

`Promise`<`void`\>

#### Defined in

[index.ts:92](https://github.com/Tumetsu/kilometrikisa-client/blob/9734559/src/index.ts#L92)

___

### updateContestLog

▸ **updateContestLog**(`contestId`, `date`, `distance`): `Promise`<`void`\>

Update distance of a single date to the Kilometrikisa.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contestId` | `number` | ContestId of the contest the entry belongs to. |
| `date` | `string` | Date in form of YYYY-MM-DD. |
| `distance` | `number` | Distance in kilometers. |

#### Returns

`Promise`<`void`\>

#### Defined in

[index.ts:77](https://github.com/Tumetsu/kilometrikisa-client/blob/9734559/src/index.ts#L77)
