Get beatmap information. Version means difficulty name.

## Function

```js
const { v1 } = require("gatari-api-wrapper");
await v1.beatmap.info(id);
```

## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| id | ``number`` | id of the beatmap difficulty

## Response

```typescript
[
  {
    artist: 'fromis_9',
    version: 'Heart',
    max_combo: 1273,
    title: 'LOVE BOMB',
    beatmapset_id: 1849271,
    beatmap_id: 3798824,
    ar: 8.5,
    od: 8.5,
    cs: 4,
    hp: 5,
    mode: 0,
    difficulty_std: 5.05061,
    difficulty_taiko: 4.58748,
    difficulty_ctb: 2.60339,
    difficulty_mania: 5.05832,
    hit_length: 179,
    total_length: 197,
    creator: 'Cellina',
    bpm: 154,
    ranked: 2,
    ranked_status_freezed: 0,
    ranking_data: 1664622153,
    rating: 10,
    playcount: 1742,
    passcount: 175
  }
]
```