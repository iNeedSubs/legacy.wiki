## GET `/api/v1/subtitles/movie`

### Query Strings

| Required |   Name    |    Default    |  Accepts   | Description                                                                                                                                                   |
| :------: | :-------: | :-----------: | :--------: | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|    ✅     | `imdb_id` |     Empty     |  `String`  | Specify the IMDB ID of the movie to get the subtitles from.                                                                                                   |
|          |  `lang`   | All languages | `LangCode` | Specify the language of the subtitles, check [here](https://github.com/Spimy/Subtitles/blob/master/src/ts/languages.ts) for the full list of available codes. |

#### Example paths

Get all subtitles: `/api/v1/subtitles/movie?imdb_id=tt6644200`

Get russian subtitles: `/api/v1/subtitles/movie?imdb_id=tt6644200&lang=ru`

### ✔️ Success Response

Code: `200`

Returns: `MovieSubtitles | EmptyList`

#### MovieSubtitles Schema

The `release_date` property is following `yyyy-mm-dd` date format.

```js
{
  title: String,
  poster: String | null,
  banner: String | null,
  release_date: String,
  available_langs: Array<Language>,
  subtitles: Array<Subtitle>
}
```

#### Subtitle Schema

```js
{
  file_name: String,
  language: String,
  download_url: String,
  episode: Number | undefined
}
```

### ❌ Error Response

Returns: `Error`

#### Error Schema

```js
{
  details: String
  errType: ErrType
}
```

#### Possible Types

| Status Code | ErrType              | Description                           |
| ----------- | -------------------- | ------------------------------------- |
| 400         | `WRONG_LANG_CODE`    | Unrecognized language code used       |
| 400         | `NO_ID`              | No ID has been passed                 |
| 404         | `WRONG_ID`           | Movie with that ID does not exist     |
| 405         | `INVALID_REQ_METHOD` | Used wrong method to make the request |
