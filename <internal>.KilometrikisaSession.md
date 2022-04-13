# Class: KilometrikisaSession

[<internal>](../wiki/%3Cinternal%3E).KilometrikisaSession

## Table of contents

### Constructors

- [constructor](../wiki/%3Cinternal%3E.KilometrikisaSession#constructor-1)

### Accessors

- [sessionCredentials](../wiki/%3Cinternal%3E.KilometrikisaSession#sessioncredentials-1)

### Methods

- [getTeamMemberStatistics](../wiki/%3Cinternal%3E.KilometrikisaSession#getteammemberstatistics-1)
- [getUserContestLogEntries](../wiki/%3Cinternal%3E.KilometrikisaSession#getusercontestlogentries-1)
- [isSessionValid](../wiki/%3Cinternal%3E.KilometrikisaSession#issessionvalid-1)

## Constructors

### constructor

• **new KilometrikisaSession**(`_credentials`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `_credentials` | [`SessionCredentials`](../wiki/%3Cinternal%3E.SessionCredentials) |

#### Defined in

[index.ts:36](https://github.com/Tumetsu/kilometrikisa-client/blob/62b45f5/src/index.ts#L36)

## Accessors

### sessionCredentials

• `get` **sessionCredentials**(): [`SessionCredentials`](../wiki/%3Cinternal%3E.SessionCredentials)

Valid session credentials for later use or persisting to database.

#### Returns

[`SessionCredentials`](../wiki/%3Cinternal%3E.SessionCredentials)

#### Defined in

[index.ts:70](https://github.com/Tumetsu/kilometrikisa-client/blob/62b45f5/src/index.ts#L70)

## Methods

### getTeamMemberStatistics

▸ **getTeamMemberStatistics**(`teamSlug`, `contestSlug`): `Promise`<{ `distanceStatistics`: [`TeamMemberDistanceStatistics`](../wiki/%3Cinternal%3E.TeamMemberDistanceStatistics)[] ; `timeStatistics`: [`TeamMemberTimeStatistics`](../wiki/%3Cinternal%3E.TeamMemberTimeStatistics)[]  }\>

Fetch statistics of team members belonging to some kilometrikisa team.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `teamSlug` | `string` | The name of the team in "slugified" format. You can pick the value from team page url on the kilometrikisa website. |
| `contestSlug` | `string` | The name of the contest in "slugified" format. You can pick the value from team page url on the kilometrikisa website when logged in. |

#### Returns

`Promise`<{ `distanceStatistics`: [`TeamMemberDistanceStatistics`](../wiki/%3Cinternal%3E.TeamMemberDistanceStatistics)[] ; `timeStatistics`: [`TeamMemberTimeStatistics`](../wiki/%3Cinternal%3E.TeamMemberTimeStatistics)[]  }\>

#### Defined in

[index.ts:43](https://github.com/Tumetsu/kilometrikisa-client/blob/62b45f5/src/index.ts#L43)

___

### getUserContestLogEntries

▸ **getUserContestLogEntries**(`contestId`, `year`): `Promise`<`any`\>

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

`Promise`<`any`\>

#### Defined in

[index.ts:56](https://github.com/Tumetsu/kilometrikisa-client/blob/62b45f5/src/index.ts#L56)

___

### isSessionValid

▸ **isSessionValid**(): `Promise`<`boolean`\>

Check if the given token and session id are still valid.

#### Returns

`Promise`<`boolean`\>

#### Defined in

[index.ts:63](https://github.com/Tumetsu/kilometrikisa-client/blob/62b45f5/src/index.ts#L63)
