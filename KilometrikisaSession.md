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

## Constructors

### constructor

• **new KilometrikisaSession**(`credentials`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `credentials` | [`SessionCredentials`](../wiki/SessionCredentials) |

#### Defined in

[KilometrikisaSession.ts:10](https://github.com/Tumetsu/kilometrikisa-client/blob/d92c888/src/KilometrikisaSession.ts#L10)

## Accessors

### sessionCredentials

• `get` **sessionCredentials**(): [`SessionCredentials`](../wiki/SessionCredentials)

Valid session credentials for later use or persisting to database.

#### Returns

[`SessionCredentials`](../wiki/SessionCredentials)

#### Defined in

[KilometrikisaSession.ts:63](https://github.com/Tumetsu/kilometrikisa-client/blob/d92c888/src/KilometrikisaSession.ts#L63)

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

[KilometrikisaSession.ts:17](https://github.com/Tumetsu/kilometrikisa-client/blob/d92c888/src/KilometrikisaSession.ts#L17)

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

[KilometrikisaSession.ts:30](https://github.com/Tumetsu/kilometrikisa-client/blob/d92c888/src/KilometrikisaSession.ts#L30)

___

### isSessionValid

▸ **isSessionValid**(): `Promise`<`boolean`\>

Check if the given token and session id are still valid.

#### Returns

`Promise`<`boolean`\>

#### Defined in

[KilometrikisaSession.ts:48](https://github.com/Tumetsu/kilometrikisa-client/blob/d92c888/src/KilometrikisaSession.ts#L48)

___

### logout

▸ **logout**(): `Promise`<`void`\>

Log out of the Kilometrikisa. Ends session and invalidates the `SessionCredential`. Further requests
require new login with username and password.

#### Returns

`Promise`<`void`\>

#### Defined in

[KilometrikisaSession.ts:56](https://github.com/Tumetsu/kilometrikisa-client/blob/d92c888/src/KilometrikisaSession.ts#L56)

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

[KilometrikisaSession.ts:41](https://github.com/Tumetsu/kilometrikisa-client/blob/d92c888/src/KilometrikisaSession.ts#L41)
