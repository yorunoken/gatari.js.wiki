Get grade by parameters

## Function

```js
const { tools } = require("gatari-api-wrapper");
await tools.accuracy({ n300, n100, n50, nmiss, nkatu, ngeki, mode, mods });
```

## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| n300 | ``number`` | 300 count
| n100 | ``number`` | 100 count
| n50 | ``number`` | 50 count
| nmiss | ``number`` | miss count
| ngeki | ``number`` | geki count
| nkatu | ``number`` | katu count
| mode | ``number`` | id of the game mode (required), `0` for `osu`, `1` for `taiko`, `2` for fruits, `3` for mania
| mods | ``number/string`` | your desired mods

## Response

```typescript
SH
```