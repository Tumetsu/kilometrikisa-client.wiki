# kilometrikisa-client

## Table of contents

### Enumerations

- [KilometrikisaErrorCode](../wiki/KilometrikisaErrorCode)
- [TeamListSortCriteria](../wiki/TeamListSortCriteria)
- [TeamSeries](../wiki/TeamSeries)

### Classes

- [KilometrikisaError](../wiki/KilometrikisaError)
- [KilometrikisaSession](../wiki/KilometrikisaSession)

### Interfaces

- [Contest](../wiki/Contest)
- [LoginCredentials](../wiki/LoginCredentials)
- [Pagination](../wiki/Pagination)
- [SessionCredentials](../wiki/SessionCredentials)
- [Team](../wiki/Team)
- [TeamMemberDistanceStatistics](../wiki/TeamMemberDistanceStatistics)
- [TeamMemberTimeStatistics](../wiki/TeamMemberTimeStatistics)
- [TeamSortOptions](../wiki/TeamSortOptions)
- [TeamStatistics](../wiki/TeamStatistics)

### Functions

- [configureRateLimit](../wiki/Exports#configureratelimit-1)
- [getAllContestUrls](../wiki/Exports#getallcontesturls-1)
- [getContest](../wiki/Exports#getcontest-1)
- [getContestByContestSlug](../wiki/Exports#getcontestbycontestslug-1)
- [getLatestContest](../wiki/Exports#getlatestcontest-1)
- [getTeamStatistics](../wiki/Exports#getteamstatistics-1)
- [getTeams](../wiki/Exports#getteams-1)
- [kilometrikisaSession](../wiki/Exports#kilometrikisasession-1)

## Functions

### configureRateLimit

▸ **configureRateLimit**(`maxRequestsPerInterval?`, `timeIntervalMs?`): `void`

Configure rate limiting values. By default the client executes at maximum 10 requests / second.

If either value is set to 0, rate limiting is disabled. Please be considerate
to the service provider if lowering these values from defaults!

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `maxRequestsPerInterval` | `number` | `10` |
| `timeIntervalMs` | `number` | `1000` |

#### Returns

`void`

#### Defined in

[rate-limit/rate-limit.ts:22](https://github.com/Tumetsu/kilometrikisa-client/blob/529cd4d/src/rate-limit/rate-limit.ts#L22)

___

### getAllContestUrls

▸ **getAllContestUrls**(): `Promise`<`string`[]\>

Returns all contest urls from the kilometrikisa site navigation menu.
To fetch the actual data of a single contest, use `getContest`.

#### Returns

`Promise`<`string`[]\>

#### Defined in

[contest/contest.ts:81](https://github.com/Tumetsu/kilometrikisa-client/blob/529cd4d/src/contest/contest.ts#L81)

___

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

[contest/contest.ts:41](https://github.com/Tumetsu/kilometrikisa-client/blob/529cd4d/src/contest/contest.ts#L41)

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

[contest/contest.ts:32](https://github.com/Tumetsu/kilometrikisa-client/blob/529cd4d/src/contest/contest.ts#L32)

___

### getLatestContest

▸ **getLatestContest**(): `Promise`<[`Contest`](../wiki/Contest)\>

Fetch latest `Contest` in Kilometrikisa.

#### Returns

`Promise`<[`Contest`](../wiki/Contest)\>

#### Defined in

[contest/contest.ts:64](https://github.com/Tumetsu/kilometrikisa-client/blob/529cd4d/src/contest/contest.ts#L64)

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

[statistics/statistics.ts:20](https://github.com/Tumetsu/kilometrikisa-client/blob/529cd4d/src/statistics/statistics.ts#L20)

___

### getTeams

▸ **getTeams**(`contestSlug`, `series?`, `page?`, `sortOptions?`): `Promise`<{ `pagination`: [`Pagination`](../wiki/Pagination) ; `teams`: [`Team`](../wiki/Team)[]  }\>

Get list of teams with their contest results. Supports rudimentary sorting options.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `contestSlug` | `string` | `undefined` | Slug of the contest. E.g. "kilometrikisa-2021" |
| `series?` | ``null`` \| [`TeamSeries`](../wiki/TeamSeries) | `undefined` | Contest series. Small, large etc. null value returns all teams regardless of the series. |
| `page` | `number` | `1` | Page to fetch. Should be >= 1. Defaults to first page. |
| `sortOptions?` | [`TeamSortOptions`](../wiki/TeamSortOptions) | `undefined` | Which criteria to use for sorting. |

#### Returns

`Promise`<{ `pagination`: [`Pagination`](../wiki/Pagination) ; `teams`: [`Team`](../wiki/Team)[]  }\>

#### Defined in

[statistics/statistics.ts:93](https://github.com/Tumetsu/kilometrikisa-client/blob/529cd4d/src/statistics/statistics.ts#L93)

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

[index.ts:39](https://github.com/Tumetsu/kilometrikisa-client/blob/529cd4d/src/index.ts#L39)
