Get user's pp graph values as seen on the profile. Pairs in the array represent represent “how many days ago” in the first argument and pp value in the second.

## Function

```js
const { v1 } = require("gatari-api-wrapper");
await v1.user.ppGraph(user, mode);
```

## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| user | ``string/number`` | id/username of the user (note that response time will be a little slower if username is provided)
| mode | ``number`` | id of the game mode (required), `0` for `osu`, `1` for `taiko`, `2` for fruits, `3` for mania

## Response

```typescript
[
  [ -59, '8758' ], [ -58, '8758' ], [ -57, '8758' ],
  [ -56, '8758' ], [ -55, '8758' ], [ -54, '8758' ],
  [ -53, '8758' ], [ -52, '8758' ], [ -51, '8758' ],
  [ -50, '8758' ], [ -49, '8758' ], [ -48, '8758' ],
  [ -47, '8758' ], [ -46, '8758' ], [ -45, '8758' ],
  [ -44, '8758' ], [ -43, '8758' ], [ -42, '8758' ],
  [ -41, '8758' ], [ -40, '8758' ], [ -39, '8758' ],
  [ -38, '8758' ], [ -37, '8758' ], [ -36, '8758' ],
  [ -35, '8758' ], [ -34, '8758' ], [ -33, '8758' ],
  [ -32, '8758' ], [ -31, '8758' ], [ -30, '8758' ],
  [ -29, '8758' ], [ -28, '8758' ], [ -27, '8758' ],
  [ -26, '8758' ], [ -25, '8758' ], [ -24, '8758' ],
  [ -23, '8758' ], [ -22, '8758' ], [ -21, '8758' ],
  [ -20, '8758' ], [ -19, '8758' ], [ -18, '8758' ],
  [ -17, '8758' ], [ -16, '8758' ], [ -15, '8758' ],
  [ -14, '8758' ], [ -13, '8758' ], [ -12, '8758' ],
  [ -11, '8758' ], [ -10, '8758' ], [ -9, '8758' ],
  [ -8, '8758' ],  [ -7, '8758' ],  [ -6, '8758' ],
  [ -5, '8758' ],  [ -4, '8758' ],  [ -3, '8758' ],
  [ -2, '8758' ],  [ -1, '8758' ],  [ 0, '8758' ]
]
```