# kilometrikisa-client

## Table of contents

### Enumerations

- [KilometrikisaErrorCode](../wiki/KilometrikisaErrorCode)
- [TeamSeries](../wiki/TeamSeries)

### Classes

- [KilometrikisaError](../wiki/KilometrikisaError)
- [KilometrikisaSession](../wiki/KilometrikisaSession)

### Interfaces

- [Contest](../wiki/Contest)
- [LoginCredentials](../wiki/LoginCredentials)
- [SessionCredentials](../wiki/SessionCredentials)
- [TeamMemberDistanceStatistics](../wiki/TeamMemberDistanceStatistics)
- [TeamMemberTimeStatistics](../wiki/TeamMemberTimeStatistics)
- [TeamStatistics](../wiki/TeamStatistics)

### Functions

- [getContest](../wiki/Exports#getcontest-1)
- [getContestByContestSlug](../wiki/Exports#getcontestbycontestslug-1)
- [getLatestContest](../wiki/Exports#getlatestcontest-1)
- [getTeamStatistics](../wiki/Exports#getteamstatistics-1)
- [kilometrikisaSession](../wiki/Exports#kilometrikisasession-1)

## Functions

### getContest

▸ **getContest**(`contestUrl`): `Promise`<[`Contest`](../wiki/Contest)\>

Scrape `Contest` data from given contest page.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contestUrl` | `string` | Url of a contest-page. For example https://www.kilometrikisa.fi/contests/kilometrikisa-2022/ |

#### Returns

`Promise`<[`Contest`](../wiki/Contest)\>

#### Defined in

[contest/contest.ts:42](https://github.com/Tumetsu/kilometrikisa-client/blob/b5283ec/src/contest/contest.ts#L42)

___

### getContestByContestSlug

▸ **getContestByContestSlug**(`contestSlug`): `Promise`<[`Contest`](../wiki/Contest)\>

An utility to fetch `Contest` with just contest page's slug.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `contestSlug` | `string` | Slug of the contest from contest page url. For example: `kilometrikisa-2022` |

#### Returns

`Promise`<[`Contest`](../wiki/Contest)\>

#### Defined in

[contest/contest.ts:33](https://github.com/Tumetsu/kilometrikisa-client/blob/b5283ec/src/contest/contest.ts#L33)

___

### getLatestContest

▸ **getLatestContest**(): `Promise`<[`Contest`](../wiki/Contest)\>

Fetch latest `Contest` in Kilometrikisa.

#### Returns

`Promise`<[`Contest`](../wiki/Contest)\>

#### Defined in

[contest/contest.ts:65](https://github.com/Tumetsu/kilometrikisa-client/blob/b5283ec/src/contest/contest.ts#L65)

___

### getTeamStatistics

▸ **getTeamStatistics**(`teamSlug`): `Promise`<[`TeamStatistics`](../wiki/TeamStatistics)[]\>

Fetch team statistics from Kilometrikisa. Does not need authentication. Returns all statistic tables
as separate data-objects. One team page might contain two statistic tables. One for regular cycling and one for
electric bikes.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `teamSlug` | `string` | The name of the team in "slugified" format. You can pick the value from team page url on the kilometrikisa website. |

#### Returns

`Promise`<[`TeamStatistics`](../wiki/TeamStatistics)[]\>

#### Defined in

[statistics/statistics.ts:18](https://github.com/Tumetsu/kilometrikisa-client/blob/b5283ec/src/statistics/statistics.ts#L18)

___

### kilometrikisaSession

▸ **kilometrikisaSession**(`credentials`): `Promise`<[`KilometrikisaSession`](../wiki/KilometrikisaSession)\>

Get a client class with API-methods to access Kilometrikisa features which require authentication with user account.
You can authenticate either with username and password or with token and sessionId.

For general once-off use and first time login you have to use username and password login. For subsequent use you
can use session credentials if you save those to database etc. once authenticated. This way you can skip the
Kilometrikisa login flow as long as your session credentials are still valid.

#### Parameters

| Name | Type |
| :------ | :------ |
| `credentials` | [`LoginCredentials`](../wiki/LoginCredentials) \| [`SessionCredentials`](../wiki/SessionCredentials) |

#### Returns

`Promise`<[`KilometrikisaSession`](../wiki/KilometrikisaSession)\>

#### Defined in

[index.ts:28](https://github.com/Tumetsu/kilometrikisa-client/blob/b5283ec/src/index.ts#L28)
