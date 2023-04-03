Get top pp plays of gatari of all time, this month or this week.

## Function

```js
const { v1 } = require("gatari-api-wrapper");
await v1.other.topScores(mode, period);
```

## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| mode | ``number`` | id of the game mode (required), `0` for `osu`, `1` for `taiko`, `2` for fruits, `3` for mania
| period | ``string`` | `all`, `month`, `week` (required)

## Response

```typescript
[
  {
    id: 79036549,
    userid: 15726,
    username: 'gamer on osu',
    beatmap_id: 1925409,
    song_name: 'KISIDA KYODAN & THE AKEBOSI ROCKETS - Shitteru? Madousho wa Donki ni mo Naru no yo [shitteru?]',
    artist: 'KISIDA KYODAN & THE AKEBOSI ROCKETS',
    title: 'Shitteru? Madousho wa Donki ni mo Naru no yo',
    version: 'shitteru?',
    beatmapset_id: 922004,
    pp: 792.71,
    time: 1649828467,
    rank: 'A',
    accuracy: 96.714744567871,
    fc: 545,
    max_combo: 470,
    mods: 72,
    privileges: 3
  }
] ...
```