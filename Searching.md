# Searching

Endpoint: `/search`\
You will use this endpoint to search for subtitles. There are 2 parameters you should consider: `query` and `language`. This will only return results by sending `GET` requests.

## Parameters
### Query

Default: `None`\
The query parameter is **REQUIRED**. If not provided, you will be given a JSON result with key of `err` followed by the message `Provide a search query.` as value.


### Language
Default: `eng`\
The language parameter is **OPTIONAL**. If you don't provide any specific language, you will be given a JSON result of all subtitles with English language.


### Type
Default: `movie`\
The type parameter is **OPTIONAL**. Available types: `movie`, `episode`, `tv series`.\
Searching using either `episode` or `tv series` type will return the same results.


## Output Results
### Invalid links
```js
[
    {
        "err": "Provide a search query."
    }
]
```

### Valid links
#### No Result
```js
[]
```

#### Results Found
```js
[
    {
        "title": String,
        "name": String,
        "language": String,
        "downloadUrl": String
    }
]
```


## Examples of valid links
```
https://subtitles-app.herokuapp.com/api/search/?query=oregairu
https://subtitles-app.herokuapp.com/api/search/?query=oregairu&language=chi
https://subtitles-app.herokuapp.com/api/search/?query=oregairu&language=chi&type=episode
```

## Examples of invalid links
```
https://subtitles-app.herokuapp.com/api/search
https://subtitles-app.herokuapp.com/api/search?query=oregairu
https://subtitles-app.herokuapp.com/api/search/?query=oregairu?language=chi
```