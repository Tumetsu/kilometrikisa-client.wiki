# Interface: Contest

## Table of contents

### Properties

- [contestId](../wiki/Contest#contestid-1)
- [endDate](../wiki/Contest#enddate-1)
- [isOpen](../wiki/Contest#isopen-1)
- [name](../wiki/Contest#name-1)
- [slug](../wiki/Contest#slug-1)
- [startDate](../wiki/Contest#startdate-1)
- [url](../wiki/Contest#url-1)

## Properties

### contestId

• **contestId**: `number`

Id which identifies contests in API calls.

#### Defined in

[contest/contest.ts:11](https://github.com/Tumetsu/kilometrikisa-client/blob/d4de2b2/src/contest/contest.ts#L11)

___

### endDate

• **endDate**: `string`

#### Defined in

[contest/contest.ts:14](https://github.com/Tumetsu/kilometrikisa-client/blob/d4de2b2/src/contest/contest.ts#L14)

___

### isOpen

• **isOpen**: `boolean`

Is the competition open currently. Utility property based on `startDate` and `endDate`. Note that it is usually
possible to submit entries to Kilometrikisa contest log few days after it has officially closed.

#### Defined in

[contest/contest.ts:24](https://github.com/Tumetsu/kilometrikisa-client/blob/d4de2b2/src/contest/contest.ts#L24)

___

### name

• **name**: `string`

#### Defined in

[contest/contest.ts:12](https://github.com/Tumetsu/kilometrikisa-client/blob/d4de2b2/src/contest/contest.ts#L12)

___

### slug

• **slug**: `string`

Last part of the contest url. E.g. `kilometrikisa-2022`.

#### Defined in

[contest/contest.ts:19](https://github.com/Tumetsu/kilometrikisa-client/blob/d4de2b2/src/contest/contest.ts#L19)

___

### startDate

• **startDate**: `string`

#### Defined in

[contest/contest.ts:13](https://github.com/Tumetsu/kilometrikisa-client/blob/d4de2b2/src/contest/contest.ts#L13)

___

### url

• **url**: `string`

#### Defined in

[contest/contest.ts:15](https://github.com/Tumetsu/kilometrikisa-client/blob/d4de2b2/src/contest/contest.ts#L15)
