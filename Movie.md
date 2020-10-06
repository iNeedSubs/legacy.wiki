## GET `/api/v1/search/movie`

Search for a movie

### Parameters

`query` *(required)*

Specify the name of the movie to search for.

### Responses

#### Success

Code: `200`

Returns: `Array<Movie>`

##### Movie Schema

The `release_date` property is following `yyyy-mm-dd` date format.

```js
{
  title: String,
  poster: String,
  banner: String,
  imdb_id: String,
  release_date: String
}
```

#### Error

Code: `405`

Returns: `Error`

##### Error Schema

```js
{
  errType: String
}
```

##### Possible Types

`NO_QUERY` - No query has been passed

`INVALID_REQUEST_METHOD` - Uses the wrong request method to make the request
