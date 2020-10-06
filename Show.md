## GET `/api/v1/search/show`

Search for a show

### Parameters

`query` *(required)*

Specify the name of the TV Show to search for.

### Responses

#### Success

Code: `200`

Returns: `Array<Show>`

##### Show Schema

The `release_date` property is following `yyyy-mm-dd` date format.

```js
{
  title: String,
  poster: String | undefined,
  banner: String | undefined,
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
  details: String
  errType: ErrType
}
```

###### ErrType Schema

`NO_QUERY` - No query has been passed or passed empty string

`INVALID_REQUEST_METHOD` - Used wrong method to make the request
