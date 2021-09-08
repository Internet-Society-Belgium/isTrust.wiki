# Directory tree

* public/
    * _locales/
        * en/
            * `messages.json`
        * fr/
            * `messages.json`
        * ...

# `messages.json` anatomy

```js
{
  "key": {
    "message": "...",
    "description": "..."
  },
  ...
}
```

"key" filed has to remain unchanged

"message" filed is the translation itself

"description" field is optional and only helps translators