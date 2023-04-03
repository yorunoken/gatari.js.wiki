Get user's favourite maps as seen the in beatmaps tab of the user profile.

## Function

```js
const { v1 } = require("gatari-api-wrapper");
await v1.user.likedMaps(user, page);
```

## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| user | ``string/number`` | id/username of the user (note that response time will be a little slower if username is provided)
| page | ``number`` | page number (optional)

## Response

```typescript
[
{
      "artist": "DragonForce",
      "beatmaps": [
        {
          "beatmap_id": 1001682,
          "difficulty_ctb": 4.40305,
          "difficulty_mania": 3.82816,
          "difficulty_std": 6.09769,
          "difficulty_taiko": 5.38866,
          "mode": 0,
          "version": "Myth"
        }
      ],
      "beatmapset_id": 382400,
      "creator": "Ponoyoshi",
      "favourite_count": 5,
      "passcount": 2110,
      "playcount": 30289,
      "ranked": 2,
      "ranked_status_freezed": 0,
      "ranking_data": 1486006727,
      "title": "Through the Fire and Flames"
    }
] ...
```