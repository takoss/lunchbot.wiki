## Using REST
You can use REST by just navigating to a certain URL, called an endpoint.

So, if you have an endpoint that is /menus/ that gives you back all the menus and your server is located at localhost:8080 (which ours is at the moment), then if you go to the address (with your browser) `localhost:8080/menus/`, you get a response in JSON.

You can also give parameters.


## UI endpoints
### Getting cafe details

Endpoint: `/cafes` <br> 
**UNIMPLEMENTED** <br>
Method: GET <br>
Returns: <br>
```
[
    {
        "id": CAFE_ID_1,
        "name": "cafeNameOne",
    },
    {
        "id": CAFE_ID_2,
        "name": "cafeNameTwo",
    }
]
```
<br>



### Getting menu details

Endpoint: `/menus/{cafe-id}` <br> 
**UNIMPLEMENTED** <br>
Method: GET <br>
Returns: <br>
```
{
    "name": "cafeName",
    "date": "date",
    "items": [
        {
            "name": "itemOneName",
            "price": "€0.00"
        },
        {
            "name": "itemTwoName",
            "price": "€1.53"
        }
    ]
}
```



