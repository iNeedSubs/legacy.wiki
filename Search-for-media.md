## GET `/api/v1/search`

### Query Strings

| Required |  Name   | Default | Accepts  | Description                                  |
| :------: | :-----: | :-----: | :------: | -------------------------------------------- |
|    ✅     | `query` |  Empty  | `String` | Specify the name of the media to search for. |
|          | `type`  |  movie  | `String` | Specify the type of the media to search for. |

#### Example paths

Search for a movie: `/api/v1/search?type=movie&query=a%20quiet%20place`

Search for a show: `/api/v1/search?type=show&query=scandal`

### ✔️ Success Response

Code: `200`

Returns: `Array<Media>`

#### Media Schema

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

| Status Code | ErrType              | Description                                     |
| ----------- | -------------------- | ----------------------------------------------- |
| 400         | `NO_QUERY`           | No query has been passed or passed empty string |
| 404         | `INVALID_TYPE`       | Type passed does not exist                      |
| 405         | `INVALID_REQ_METHOD` | Used wrong method to make the request           |

