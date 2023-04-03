Get user's pinned scores showcased in the profile.

## Function

```js
const { v1 } = require("gatari-api-wrapper");
await v1.user.pinned(user, { mode, page, length });
```

## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| user | ``string/number`` | id/username of the user (note that response time will be a little slower if username is provided)
| mode | ``number`` | id of the game mode (required), `0` for `osu`, `1` for `taiko`, `2` for fruits, `3` for mania
| page | ``number`` | page number (optional)
| length | ``number`` | page length (optional)

## Response

```typescript
[
    {
      "accuracy": 95.678436279297,
      "beatmap": {
        "ar": 9.5,
        "beatmap_id": 1256809,
        "beatmap_md5": "cc4cbed3121f14b7d59ccc3d8164ae71",
        "beatmapset_id": 594170,
        "bpm": 190,
        "creator": "Drummer",
        "difficulty": 6.12744,
        "fc": 4295,
        "hit_length": 639,
        "od": 8.8,
        "ranked": 2,
        "ranked_status_frozen": 0,
        "song_name": "Avenged Sevenfold - Save Me [Tragedy]"
      },
      "completed": 2,
      "count_100": 202,
      "count_300": 2995,
      "count_50": 2,
      "count_gekis": 460,
      "count_katu": 137,
      "count_miss": 2,
      "full_combo": false,
      "id": 15767838,
      "isfav": true,
      "max_combo": 879,
      "mods": 16,
      "play_mode": 0,
      "pp": 151.24,
      "ranking": "A",
      "score": 51541182,
      "time": "2018-07-04T06:33:45+02:00",
      "views": 0
    }
] ...
```