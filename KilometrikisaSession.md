# Class: KilometrikisaSession

A class which offers API for all requests which require authentication to the
Kilometrikisa site.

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
- [updateMinuteContestLog](../wiki/KilometrikisaSession#updateminutecontestlog-1)

## Constructors

### constructor

• **new KilometrikisaSession**(`credentials`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `credentials` | [`SessionCredentials`](../wiki/SessionCredentials) |

#### Defined in

[KilometrikisaSession.ts:14](https://github.com/Tumetsu/kilometrikisa-client/blob/fa77ef0/src/KilometrikisaSession.ts#L14)

## Accessors

### sessionCredentials

• `get` **sessionCredentials**(): [`SessionCredentials`](../wiki/SessionCredentials)

Valid session credentials for later use or persisting to database.

#### Returns

[`SessionCredentials`](../wiki/SessionCredentials)

#### Defined in

[KilometrikisaSession.ts:87](https://github.com/Tumetsu/kilometrikisa-client/blob/fa77ef0/src/KilometrikisaSession.ts#L87)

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

[KilometrikisaSession.ts:21](https://github.com/Tumetsu/kilometrikisa-client/blob/fa77ef0/src/KilometrikisaSession.ts#L21)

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

[KilometrikisaSession.ts:34](https://github.com/Tumetsu/kilometrikisa-client/blob/fa77ef0/src/KilometrikisaSession.ts#L34)

___

### isSessionValid

▸ **isSessionValid**(): `Promise`<`boolean`\>

Check if the given token and session id are still valid.

#### Returns

`Promise`<`boolean`\>

#### Defined in

[KilometrikisaSession.ts:72](https://github.com/Tumetsu/kilometrikisa-client/blob/fa77ef0/src/KilometrikisaSession.ts#L72)

___

### logout

▸ **logout**(): `Promise`<`void`\>

Log out of the Kilometrikisa. Ends session and invalidates the `SessionCredential`. Further requests
require new login with username and password.

#### Returns

`Promise`<`void`\>

#### Defined in

[KilometrikisaSession.ts:80](https://github.com/Tumetsu/kilometrikisa-client/blob/fa77ef0/src/KilometrikisaSession.ts#L80)

___

### updateContestLog

▸ **updateContestLog**(`contestId`, `date`, `distance`, `isEbike?`): `Promise`<`void`\>

Update distance of a single date to the Kilometrikisa.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `contestId` | `number` | `undefined` | ContestId of the contest the entry belongs to. |
| `date` | `string` | `undefined` | Date in form of YYYY-MM-DD. |
| `distance` | `number` | `undefined` | Distance in kilometers. |
| `isEbike` | `boolean` | `false` | Should the log be flagged as ebike |

#### Returns

`Promise`<`void`\>

#### Defined in

[KilometrikisaSession.ts:46](https://github.com/Tumetsu/kilometrikisa-client/blob/fa77ef0/src/KilometrikisaSession.ts#L46)

___

### updateMinuteContestLog

▸ **updateMinuteContestLog**(`contestId`, `date`, `hours`, `minutes`, `isEbike?`): `Promise`<`void`\>

Update minutes and hours of a single date to the Kilometrikisa.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `contestId` | `number` | `undefined` | ContestId of the contest the entry belongs to. |
| `date` | `string` | `undefined` | Date in form of YYYY-MM-DD. |
| `hours` | `number` | `undefined` | Hours spent riding at specified date |
| `minutes` | `number` | `undefined` | Minutes spent riding at specified date |
| `isEbike` | `boolean` | `false` | Should the log be flagged as ebike |

#### Returns

`Promise`<`void`\>

#### Defined in

[KilometrikisaSession.ts:59](https://github.com/Tumetsu/kilometrikisa-client/blob/fa77ef0/src/KilometrikisaSession.ts#L59)
