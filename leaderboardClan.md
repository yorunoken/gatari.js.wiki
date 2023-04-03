Get clan leaderboard, 50 players per page.

## Function

```js
const { v1 } = require("gatari-api-wrapper");
await v1.leaderboard.clan(page);
```

## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| page | ``number`` | page number (optional)

## Response

```typescript
[  
  {
    user: 7673,
    username: 'Vladucanish',
    country: 'KP',
    ranked_score: 22813363515,
    pp: 9977,
    accuracy: 97.915184020996,
    playcount: 9378,
    level: 100,
    clan: { id: 2451, abbr: 'JIM' },
    active: true
  }
] ...
```