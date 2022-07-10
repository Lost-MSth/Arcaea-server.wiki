# Brief introduction
Since v2.4, API interface has been added. You can use it to get or change data in the database.  
> It is still in building.

# Standard
Now some standards will be given.

## Request
For instance:
```http
GET /api/v1/users/2000001/best HTTP/1.1
Content-Length: 113
Host: 192.168.1.101
User-Agent: Python-urllib/3.7
Accept: application/json; charset=utf-8
Content-Type: application/json;charset=utf-8
Accept-Encoding: gzip
Token: 123
Connection: close

{"limit": "2", "offset": "0", "query": {}, "fuzzy_query": {}, "sort": [{"column": "song_id"}, {"column": "score", "order": "DESC"}]}
```

### Query
In some requests, you can give some query parameters.
- limit
- offset
- query
- fuzzy_query
- sort
  
They will help you to get better data.  
For example:
```json
{"limit": "2", "offset": "0", "query": {}, "fuzzy_query": {}, "sort": [{"column": "song_id"}, {"column": "score", "order": "DESC"}]}
```

#### **limit**
An integer.  
It is obviously a limit of data from the server.

### **offset**
An integer.  
It must be together with **limit**. It can make the data show from an offset.  
For example, if `offset=5` and `limit=3`, the data from 5 to 7 will be returned.

### **query**
A JSON object.  
It can help you search something. Key should be one of a searchable parameter and value should be the exact value of the searchable parameter.  
For example, if you give `{"song_id": "dement"}` , it means searching data with `song_id = "dement"`.

### **fuzzy_query**
A JSON object.  
Just like `query`, however the search will be `song_id like "%dement%"`.

### **sort**
A JSON array. In each array, it should be a JSON object.  
The order in the array determines the sort priority. Every JSON object should give a sortable parameter named **column** and a sort **order**(ASC or DESC). The default sort order is ASC.

## Response
For instance:
```http
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 541
Server: Werkzeug/1.0.1 Python/3.7.3
Date: Sun, 23 May 2021 13:11:34 GMT
Connection: close

{"code":0,"data":{"data":[{"best_clear_type":1,"clear_type":1,"difficulty":2,"health":100,"miss_count":2,"modifier":0,"near_count":24,"perfect_count":963,"rating":10.79625,"score":9859250,"shiny_perfect_count":808,"song_id":"aiueoon","time_played":1615784156},{"best_clear_type":1,"clear_type":1,"difficulty":2,"health":100,"miss_count":28,"modifier":0,"near_count":74,"perfect_count":938,"rating":9.58587,"score":9375761,"shiny_perfect_count":761,"song_id":"alexandrite","time_played":1616388560}],"user_id":2000001},"msg":""}

```



## Error Code

| Code | Explanation                |
| ---- | -------------------------- |
| 0    | Success                    |
| -1   | See status code            |
| -2   | No data                    |
| -3   | No data or user            |
| -4   | No user_id                 |
| -100 | Wrong post data            |
| -101 | Wrong data type            |
| -102 | Wrong query parameter      |
| -103 | Wrong sort parameter       |
| -104 | Wrong sort order parameter |
| -200 | No permission              |
| -201 | Wrong username or password |
| -202 | User is banned             |
| -203 | Username exists            |
| -204 | Email address exists       |
| -999 | Unknown error              |


# Power Management

## Superpower
It means API interface full control permission. The token of this superpower can be set in **setting.py**. The superpower can do all the things which the API interface can do and it doesn't represent any user.

## Role
The default role is **user**.

## Power