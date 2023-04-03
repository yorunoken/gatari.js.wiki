Get the leaderboard of a specific beatmap

## Function

```js
const { v1 } = require("gatari-api-wrapper");
await v1.beatmap.leaderboard(mode, id);
```

## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| mode | ``number`` | id of the game mode (required), `0` for `osu`, `1` for `taiko`, `2` for fruits, `3` for mania
| id | ``number`` | id of the beatmap difficulty (required)

## Response

```typescript
[
  {
    friend: 0,
    id: 83431733,
    userid: 26534,
    score: 15620425,
    accuracy: 97.015678405762,
    rank: 'A',
    max_combo: 878,
    count_300: 631,
    count_100: 25,
    count_50: 0,
    gekis_count: 143,
    katus_count: 19,
    count_miss: 3,
    mods: 64,
    pp: 352.12,
    play_mode: 0,
    time: 1664299332,
    country: 'RU',
    fc: 891,
    username: 'Gleb'
  }
] ...
```