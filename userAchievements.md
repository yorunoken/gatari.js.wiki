Get user’s achievements showcased in the profile. Includes both official server achievements and gatari-specific ones. enable stands for "acquired", API only returns 1.

    Achievement categories:
        0 Skill
        1 Dedication
        2 Mods
        3 Secret


## Function

```js
const { v1 } = require("gatari-api-wrapper");
await v1.user.achievements(user, mode);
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
          "category": 0,
          "color": "brown",
          "description": "Your dedication has paid off. Welcome to the top 1,000!",
          "enable": 1,
          "icon": "all-skill-highranker-1",
          "name": "I can see the top",
          "time": 1548103319
        },
        {
          "category": 0,
          "color": "gray",
          "description": "There's no stopping you, is there? Welcome to the top 500!",
          "enable": 1,
          "icon": "all-skill-highranker-2",
          "name": "The gradual rise",
          "time": 1548103319
        },
        {
          "category": 0,
          "color": "yellow",
          "description": " Welcome to the top 250. Never give up!",
          "enable": 1,
          "icon": "all-skill-highranker-3",
          "name": "Scaling up",
          "time": 1548103319
        },
        {
          "category": 0,
          "color": "blue",
          "description": "Pro tier. Welcome to the top 100!",
          "enable": 1,
          "icon": "all-skill-highranker-4",
          "name": "Top player",
          "time": 1548103319
        }
      ],
      "name": "Skill"
    },
    "1": {
      "achievements": [],
      "name": "Dedication"
    },
    "2": {
      "achievements": [
        {
          "category": 2,
          "color": "pink",
          "description": "You can't stop the rock.",
          "enable": 1,
          "icon": "all-intro-hardrock",
          "name": "Rock Around The Clock",
          "time": 1548103319
        },
        {
          "category": 2,
          "color": "pink",
          "description": "Having a right ol' time. One and a half of them, almost.",
          "enable": 1,
          "icon": "all-intro-doubletime",
          "name": "Time And A Half",
          "time": 1548103319
        },
        {
          "category": 2,
          "color": "pink",
          "description": "Founded in the fine tradition of changing things that were just fine as they were.",
          "enable": 1,
          "icon": "all-intro-nightcore",
          "name": "Sweet Rave Party",
          "time": 1548103319
        },
        {
          "category": 2,
          "color": "pink",
          "description": "I can see just perfectly.",
          "enable": 1,
          "icon": "all-intro-hidden",
          "name": "Blindsight",
          "time": 1548103319
        },
        {
          "category": 2,
          "color": "pink",
          "description": "Harder than it looks, probably because it's hard to look.",
          "enable": 1,
          "icon": "all-intro-flashlight",
          "name": "Are You Afraid Of The Dark?",
          "time": 1562008358
        },
        {
          "category": 2,
          "color": "pink",
          "description": "Sometimes you just want to take it easy.",
          "enable": 1,
          "icon": "all-intro-easy",
          "name": "Dial It Right Back",
          "time": 1548103319
        },
        {
          "category": 2,
          "color": "pink",
          "description": "Safety nets are fun!",
          "enable": 1,
          "icon": "all-intro-nofail",
          "name": "Risk Averse",
          "time": 1548103319
        },
        {
          "category": 2,
          "color": "pink",
          "description": "You got there. Eventually.",
          "enable": 1,
          "icon": "all-intro-halftime",
          "name": "Slowboat",
          "time": 1559657270
        }
      ],
      "name": "Mod Introduction"
    },
    "3": {
      "achievements": [
        {
          "category": 3,
          "color": "purple",
          "description": "Accuracy is really underrated.",
          "enable": 1,
          "icon": "all-secret-rank-s",
          "name": "S-Ranker",
          "time": 1549479968
        },
        {
          "category": 3,
          "color": "purple",
          "description": "Endure.",
          "enable": 1,
          "icon": "all-secret-perseverance",
          "name": "Perseverance",
          "time": 1548103319
        },
        {
          "category": 3,
          "color": "purple",
          "description": "Places to be, things to do.",
          "enable": 1,
          "icon": "all-secret-ntts",
          "name": "No Time To Spare",
          "time": 1549204605
        },
        {
          "category": 3,
          "color": "purple",
          "description": "That wasn't easy at all!",
          "enable": 1,
          "icon": "osu-secret-deception",
          "name": "Behold No Deception",
          "time": 1548510838
        },
        {
          "category": 3,
          "color": "purple",
          "description": "Begin the Gatari Renaissance.",
          "enable": 1,
          "icon": "all-secret-qatar",
          "name": "Re:Gatari",
          "time": 1549472609
        }
      ],
      "name": "Hush-Hush"
    }
  }
```