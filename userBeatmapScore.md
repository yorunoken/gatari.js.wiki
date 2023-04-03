Get user's score on a specific map

## Function

```js
const { v1 } = require("gatari-api-wrapper");
await v1.user.beatmapScore(user, mode, beatmap_id);
```

## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| user | ``string/number`` | id/username of the user (note that response time will be a little slower if username is provided)
| mode | ``number`` | id of the game mode (required), `0` for `osu`, `1` for `taiko`, `2` for fruits, `3` for mania
| beatmap_id | ``number`` | id of the beatmap (required)

## Response

```typescript
{
  accuracy: 92.528221130371,
  count_100: 122,
  count_300: 997,
  count_50: 3,
  count_miss: 0,
  id: 85486456,
  max_combo: 1273,
  mods: 64,
  play_mode: 0,
  pp: 405.79,
  rank: 'A',
  score: 36299292,
  time: 1680438250,
  top: 18,
  mods_name: 'DT'
}
```