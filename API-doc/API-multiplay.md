# `/multiplay`

## `/rooms`

### GET

To get some rooms' infomation in Link Play.

> Experimental (Not stable)

- power required: 'select'
- query: Only `limit` and `offset` are allowed. The maximum of `limit` is 100.
- response data: `dict`
  - amount: `int`
  - offset: `int`
  - limit: `int`
  - has_more: `bool`
  - rooms: `list[dict]`
