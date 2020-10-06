## GET `/api/v1/subtitles/movie`

Get subtitle files for a movie

### Parameters

`imdb_id` *(required)*

Specify the IMDB ID of the movie to get the subtitles from.

`lang` *(optional)*

Default: all languages

Only accepts: `LangCode`

Specify the language of the subtitles needed, check [here](https://github.com/Spimy/Subtitles/blob/master/src/ts/languages.ts) for the full list of available language codes.

### Responses

#### Success

Code: `200`

Returns: `MovieSubtitles | EmptyList`

##### MovieSubtitles Schema

The `release_date` property is following `yyyy-mm-dd` date format.

```js
{
  title: String,
  poster: String | undefined,
  banner: String | undefined,
  release_date: String,
  subtitles: Array<Subtitle>
}
```

##### Subtitle Schema

```js
{
  file_name: String,
  download_url: String,
}
```

#### Error

Code: `405`

Returns: `Error`

##### Error Schema

```js
{
  details: String
  errType: ErrType
}
```

###### Possible Types

`NO_ID` - No IMDB ID has been passed

`WRONG_ID` - Movie with that IMDB ID does not exist

`WRONG_LANG_CODE` - Unrecognized language code used

`INVALID_REQUEST_METHOD` - Used wrong method to make the request
