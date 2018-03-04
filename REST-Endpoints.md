## Using REST

We use REST by navigating to a URL called an endpoint.

Given an endpoint `/menus/` that returns all the saved menus and a Spring server located at `localhost:8080`, we can send a GET request to `localhost:8080/menus/`, which will yield a response in JSON. It is also possible to give parameters.

## Endpoints

### Cafe details

* Endpoint: `/cafes`
* Method: GET
* Returns:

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

### Menu details

* Endpoint: `/menus/{cafe-id}/menu`
* Method: GET
* Returns: (returns only EUR currency at the moment)

Example query: `/menus/1/menu`

The topmost `id` is the identification number of the menu.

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