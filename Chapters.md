# Directory tree

```
src/
└─ background/
   └─ chapters/
      └─ data.ts
```

# `data.ts` anatomy

## Country with only one chapter
```js
{
    country: {
        isoCode: '...',
    },
    regions: [
        {
            url: '...',
        },
    ],
}
```

## Country with several chapters
```js
{
    country: {
        isoCode: '...',
    },
    regions: [
        {
            url: '...',
            latitude: ...,
            longitude: ...,
        },
        {
            url: '...',
            latitude: ...,
            longitude: ...,
        },
    ],
}
```

latitude and longitude can be found on https://www.openstreetmap.org/