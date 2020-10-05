# Endpoint: `/search`
Accepted request methods: `GET`. Every other request methods will be denied and raise a `405 Method Not Allowed` error.\
There are 3 different sub endpoints for searching: `movie`, `show` and `subtitles`.\
This page will cover the all-purpose search endpoint i.e. you can search for anything using this single endpoint.

Example:

```
/api/v1/search?query=avengers&type=movie&return=subtitles&lang=eng
```
N.B. The word "media" is used as a general purpose word describing either a movie or a tv show.


## Parameters
### Query

Default: `None`\
Parameter name: `query`\
This parameter is **REQUIRED**. Provide the title of any media to search for. If no query has been provided, you will receive a `400 BAD REQUEST` error returning a JSON object with property `detail` containing an error message.


### Language

Default: `eng`\
Parameter name: `lang`\
Available options: [Language Page](https://github.com/Spimy/Subtitles/blob/master/src/ts/languages.ts)\
This parameter is **OPTIONAL**. Only needed if the [`return`](#return-type) parameter is set to `subtitles`. If you want the subtitles for every languages to be found then set the parameter to `null` or `None`.


### Return Type

Default: `media`\
Parameter name: `return`\
Available options: `media`, `subtitles`\
This parameter is **OPTIONAL**. Define what needs to be returned. If this is set to `media`, it will return results for _movies_ by default as this is controlled by the [`media`](#media-type) parameter.


### Media Type

Default: `movie`\
Parameter name: `type`\
Available options: `movie`, `tv`\
The type parameter is **OPTIONAL**. Define the type of media to be returned. If this is set to `tv` and [`return`](#return-type) is set to `subtitles` then the results will have an extra property of `episode` to define what episode the show belongs to.


## Output Results
### Invalid parameters
#### No query

```js
{"detail": "Provide a search query."}
```


#### Invalid media type

```js
{"detail": "Unknown media type provided: movie or tv"}
```


#### Invalid return type

```js
{"detail": "Unknown return type provided: media or subtitles."}
```


#### Invalid request method

```js
{"detail": "Method "<method_provided>" not allowed."}
```


### Valid parameters
#### No Result

```js
[]
```


#### Results Found

The results returned are the same for the 3 other search endpoints.


##### Media

Release date format: `yyyy-mm-dd`
```js
[
    {
        title: String,
        poster: String,
        banner: String,
        imdb_id: String,
        release_date: String
    }
]
```


##### Subtitles

`title` is the title of the media.\
`name` is the name of the subtitle file.\
`episode` will not be in the results if the media type is `movie`.

```js
[
    {
        title: String,
        poster?: String,
        banner?: String,
        imdb_id: String,
        release_date: String,
        name: String,
        language: String,
        download_url: String,
        episode?: String | undefined
    }
]
```
