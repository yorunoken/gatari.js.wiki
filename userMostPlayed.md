Get user's most played maps.

## Function

```js
const { v1 } = require("gatari-api-wrapper");
await v1.user.top(user, { mode, page });
```

## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| user | ``string/number`` | id/username of the user (note that response time will be a little slower if username is provided)
| mode | ``number`` | id of the game mode (required), `0` for `osu`, `1` for `taiko`, `2` for fruits, `3` for mania
| page | ``number`` | page number (optional)

## Response

```typescript
[
{
  artist: 'Feint',
  beatmap_id: 847314,
  beatmapset_id: 128931,
  creator: 'eLy',
  difficulty: 5.13907,
  latest_play: '2023-03-30T16:21:50Z',
  playcount: 90,
  song_name: 'Feint - Tower Of Heaven (You Are Slaves) [Extra]',   
  title: 'Tower Of Heaven (You Are Slaves)',
  version: 'Extra'
}
] ...
```