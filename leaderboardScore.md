Get ranked score leaderboard, 50 players per page.

## Function

```js
const { v1 } = require("gatari-api-wrapper");
await v1.leaderboard.score(mode, page, country);
```

## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| mode | ``number`` | id of the game mode (required), `0` for `osu`, `1` for `taiko`, `2` for fruits, `3` for mania
| page | ``number`` | page number (optional)
| country | ``string`` | 2-letter country code. None will get all players

## Response

```typescript
[
  {
    user: 6246,
    username: 'Lord Abaddon',
    country: 'RU',
    ranked_score: 22804304027,
    pp: 6249,
    accuracy: 99.097213745117,
    playcount: 25524,
    level: 100,
    clan: { id: 233, abbr: 'MLG' },
    active: false
  }
] ...
```