## GET `/api/v1/subtitles`

### Query Strings

| Required |   Name    |    Default    |  Accepts   | Description                                                                                                                                                   |
| :------: | :-------: | :-----------: | :--------: | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|    ✅     | `imdb_id` |     Empty     |  `String`  | Specify the IMDB ID of the media to get the subtitles from.                                                                                                   |
|          |  `lang`   | All languages | `LangCode` | Specify the language of the subtitles, check [here](https://github.com/Spimy/Subtitles/blob/master/src/ts/languages.ts) for the full list of available codes. |

#### Example paths

Get English subtitles: `/api/v1/subtitles?imdb_id=tt6644200&lang=eng`

### ✔️ Success Response

Code: `200`

Returns: `Subtitles | EmptyList`

#### Subtitles Schema

The `release_date` property is following `yyyy-mm-dd` date format.

```js
{
  available_langs: Array<LangCode>,
  subtitles: Array<Subtitle>
}
```

#### Subtitle Schema

```js
{
  file_name: String,
  language: String,
  download_url: String,
  season?: Number,
  episode?: Number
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
| 404         | `WRONG_ID`           | Media with that ID does not exist     |
| 405         | `INVALID_REQ_METHOD` | Used wrong method to make the request |
