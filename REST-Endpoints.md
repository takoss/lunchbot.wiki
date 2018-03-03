## Using REST
You can use REST by just navigating to a certain URL, called an endpoint.

So, if you have an endpoint that is /menus/ that gives you back all the menus and your server is located at localhost:8080 (which ours is at the moment), then if you go to the address (with your browser) `localhost:8080/menus/`, you get a response in JSON.

You can also give parameters.


## UI endpoints
### Getting cafe details

Endpoint: `/cafes` <br> 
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
### Getting menu details

Endpoint: `/menus/{cafe-id}/menu` <br> 
Method: GET <br>
Returns: (returns only EUR currency at the moment)<br>
(example for query: /menus/1/menu, the topmost ID is the ID of the menu)
```
{
    "id": 56,
    "name": "Ehitajate tee 5, Tallinn (TTÜ, peahoone)",
    "date": "26.02.2018",
    "menuItems": [
        {
            "id": 496,
            "name": "Seenepüreesupp",
            "currency": "EUR",
            "price_big_decimal": 1.2,
            "price_string": "€1.20"
        },
        {
            "id": 497,
            "name": "Aedvilja -  kalasupp kinoaga",
            "currency": "EUR",
            "price_big_decimal": 2,
            "price_string": "€2.00"
        }
    ]
}
```
