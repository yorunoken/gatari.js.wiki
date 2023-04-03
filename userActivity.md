Get user's activity as seen on profile. Always retrieves 5 last events. data attribute represents additional information based on the event type.

## Function

```js
const { v1 } = require("gatari-api-wrapper");
await v1.user.activity(user, mode);
```

## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| user | ``string/number`` | id/username of the user (note that response time will be a little slower if username is provided)
| mode | ``number`` | id of the game mode (required), `0` for `osu`, `1` for `taiko`, `2` for fruits, `3` for mania

## Response

```typescript
[
    {
      "data": [
        35543074,
        {
          "rank": "S"
        }
      ],
      "id": 1440645,
      "log": "achieved #4 rank on <a href='/b/1946302'>supercell - Mr.Downer [Insane]</a>",
      "mode": 0,
      "time": 1567162138,
      "type": 2,
      "userid": 1000
    },
    {
      "data": [
        35380315,
        {
          "rank": "A"
        }
      ],
      "id": 1426022,
      "log": "achieved #7 rank on <a href='/b/281631'>OSTER project - Capriccio of My Mind [Extra AR10]</a>",
      "mode": 0,
      "time": 1566903410,
      "type": 2,
      "userid": 1000
    },
    {
      "data": [
        35377381,
        {
          "rank": "A"
        }
      ],
      "id": 1425782,
      "log": "achieved #88 rank on <a href='/b/1536777'>nameless - Toumei Elegy [NiNo's Insane]</a>",
      "mode": 0,
      "time": 1566900151,
      "type": 2,
      "userid": 1000
    },
    {
      "data": [
        35377143,
        {
          "rank": "A"
        }
      ],
      "id": 1425758,
      "log": "achieved #12 rank on <a href='/b/1649990'>THE ORAL CIGARETTES - ReI [NiNo's Insane]</a>",
      "mode": 0,
      "time": 1566899875,
      "type": 2,
      "userid": 1000
    },
    {
      "data": [
        35376499,
        {
          "rank": "A"
        }
      ],
      "id": 1425697,
      "log": "achieved #9 rank on <a href='/b/856552'>Eiko Shimamiya - Higurashi no Naku Koro ni [Kihhou's Insane]</a>",
      "mode": 0,
      "time": 1566899124,
      "type": 2,
      "userid": 1000
    }
  ]
```