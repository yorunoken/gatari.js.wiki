Get user's recent scores

## Function

```js
const { v1 } = require("gatari-api-wrapper");
await v1.user.recent(user, { mode, page, length, include_fails });
```
## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| user | ``string/number`` | id/username of the user (note that response time will be a little slower if username is provided)
| mode | ``number`` | id of the game mode (required), `0` for `osu`, `1` for `taiko`, `2` for fruits, `3` for mania
| page | ``number`` | page number (optional)
| length | ``number`` | page length (optional)
| include_fails | ``number`` | whether or not to return failed plays, `1` returns failed plays, `0` does not. defaults to 0 (optional)

## Response

```typescript
[
{
  accuracy: 87.142036437988,
  beatmap: {
    ar: 10,
    artist: 'Rings of Saturn',
    beatmap_id: 1080393,
    beatmap_md5: '15ea0a7a4e31433b160f8935963d5928',
    beatmapset_id: 507278,
    bpm: 270,
    creator: 'HML',
    difficulty: 7.62843,
    fc: 867,
    hit_length: 70,
    od: 9.2,
    ranked: 5,
    ranked_status_frozen: 0,
    song_name: "Rings of Saturn - Senseless Massacre (Cut Ver.) [Fenza's Genocide]",
    title: 'Senseless Massacre (Cut Ver.)',
    version: "Fenza's Genocide",
    status: 'loved'
  },
  comments_count: 0,
  completed: 3,
  count_100: 104,
  count_300: 472,
  count_50: 3,
  count_gekis: 71,
  count_katu: 53,
  count_miss: 3,
  full_combo: false,
  id: 85492193,
  isfav: false,
  max_combo: 312,
  mods: 0,
  play_mode: 0,
  pp: 0,
  ranking: 'B',
  score: 1873898,
  time: 1680552952,
  views: 0,
  mods_name: 'NM'
}
] ...
``