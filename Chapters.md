# Directory tree

* src/
    * popup/
        * data/
            * `chapters.ts`

# `chapters.ts` anatomy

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