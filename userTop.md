Get user's best scores by pp.


## Function

```js
const { v1 } = require("gatari-api-wrapper");
await v1.user.top(user, { mode, page, length, mods});
```

## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| user | ``string/number`` | id/username of the user (note that response time will be a little slower if username is provided)
| mode | ``number`` | id of the game mode (required), `0` for `osu`, `1` for `taiko`, `2` for fruits, `3` for mania
| page | ``number`` | page number (optional)
| length | ``number`` | page length (optional)
| mods | ``number/string`` | sort scores by mod (optional)

## Response

```typescript
[
{
  accuracy: 92.528221130371,
  beatmap: {
    ar: 8.5,
    artist: 'fromis_9',
    beatmap_id: 3798824,
    beatmap_md5: '2076b3a1b0124acdb5d367b4b9ef4ba1',
    beatmapset_id: 1849271,
    bpm: 154,
    creator: 'Cellina',
    difficulty: 5.05061,
    fc: 1273,
    hit_length: 179,
    od: 8.5,
    ranked: 2,
    ranked_status_frozen: 0,
    song_name: 'fromis_9 - LOVE BOMB [Heart]',
    title: 'LOVE BOMB',
    version: 'Heart',
    status: 'ranked'
  },
  comments_count: 0,
  completed: 3,
  count_100: 122,
  count_300: 997,
  count_50: 3,
  count_gekis: 147,
  count_katu: 62,
  count_miss: 0,
  full_combo: true,
  id: 85486456,
  isfav: false,
  max_combo: 1273,
  mods: 64,
  play_mode: 0,
  pp: 405.79,
  ranking: 'A',
  score: 36299292,
  time: 1680438250,
  views: 0,
  mods_name: 'DT'
}
] ...
```