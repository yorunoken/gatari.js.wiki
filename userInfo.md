Get user's general info. If user doesn’t exist, is restricted or hidden, the stats field will be empty array.

## Function

```js
const { v1 } = require("gatari-api-wrapper");
await v1.user.info(user);
```
## Parameters

| Parameter | Type | Description
| --------- | ---- | -----------
| user | ``string/number`` | id/username of the user (required) (note that response time will be a little slower if username is provided)

## Response

```typescript
[
  {
    abbr: 'UOH',
    clanid: 2334,
    country: 'SE',
    custom_hue: -1,
    favourite_mode: 0,
    followers_count: 6,
    id: 26572,
    is_online: 0,
    latest_activity: 1680553798,
    play_style: 6,
    privileges: 3,
    registered_on: 1660685802,
    username: 'neriv',
    username_aka: ''
  }
]
```