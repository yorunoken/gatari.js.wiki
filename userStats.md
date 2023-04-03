Get user's stats. If user doesn’t exist or is restricted or hidden, the stats field will be empty object.

## Function

```js
const { v1 } = require("gatari-api-wrapper");
await v1.user.stats(user, mode);
```
## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| user | ``string/number`` | id/username of the user (required) (note that response time will be a little slower if username is provided)
| mode | ``number`` | id of the game mode (required), `0` for `osu`, `1` for `taiko`, `2` for fruits, `3` for mania

## Response

```typescript
{
  a_count: 56,
  avg_accuracy: 92.766746520996,
  avg_accuracy_ap: 0,
  avg_accuracy_rx: 90.088104248047,
  avg_hits_play: 429.26,
  country_rank: 13,
  country_rank_ap: 35,
  country_rank_rx: 35,
  id: 26572,
  level: 97,
  level_progress: 72,
  max_combo: 3000,
  playcount: 6719,
  playtime: 561135,
  pp: 4069,
  pp_4k: 0,
  pp_7k: 7,
  pp_ap: 0,
  pp_rx: 1,
  rank: 3090,
  rank_ap: null,
  rank_rx: 9897,
  ranked_score: 2637185761,
  replays_watched: 6,
  s_count: 19,
  sh_count: 0,
  total_hits: 2884218,
  total_score: 11660515387,
  x_count: 0,
  xh_count: 0
}
```