## GET `/api/v1/search/show`

### Query Strings

| Required |  Name   | Default | Accepts  | Description                                 |
| :------: | :-----: | :-----: | :------: | ------------------------------------------- |
|    ✅     | `query` |  Empty  | `String` | Specify the name of the show to search for. |

#### Example paths

Search: `/api/v1/subtitles/movie?query=scandal`

### ✔️ Success Response

Code: `200`

Returns: `Array<Show>`

#### Show Schema

The `release_date` property is following `yyyy-mm-dd` date format.

```js
{
  title: String,
  poster: String | null,
  banner: String | null,
  imdb_id: String,
  release_date: String
}
```

### ❌ Error Response

Returns: `Error`

##### Error Schema

```js
{
  details: String
  errType: ErrType
}
```

#### Possible Types

| Status Code | ErrType              | Description                                     |
| ----------- | -------------------- | ----------------------------------------------- |
| 400         | `NO_QUERY`           | No query has been passed or passed empty string |
| 405         | `INVALID_REQ_METHOD` | Used wrong method to make the request           |
