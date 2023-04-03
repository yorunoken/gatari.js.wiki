Get accuracy by parameters

## Function

```js
const { tools } = require("gatari-api-wrapper");
await tools.accuracy({ n300, n100, n50, nmiss, ngeki, nkatu, mode });
```

## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| n300 | ``number`` | 300 count
| n100 | ``number`` | 100 count
| n300 | ``number`` | 300 count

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