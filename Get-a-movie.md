## GET `/api/v1/media/movie`

### Query Strings

| Required |   Name    | Default | Accepts  | Description                              |
| :------: | :-------: | :-----: | :------: | ---------------------------------------- |
|    ✅     | `imdb_id` |  Empty  | `String` | Specify the IMDB ID of the movie to get. |

#### Example paths

Get a movie: `/api/v1/media/movie?imdb_id=tt6644200`

### ✔️ Success Response

Code: `200`

Returns: `Movie`

#### Movie Schema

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
  details: String,
  type: ErrType
}
```

#### Possible Types

| Status Code | ErrType              | Description                              |
| ----------- | -------------------- | ---------------------------------------- |
| 400         | `NO_ID`              | Empty string or no query has been passed |
| 404         | `NOT_FOUND`          | The data has not been found for that ID  |
| 405         | `INVALID_REQ_METHOD` | Used wrong method to make the request    |

