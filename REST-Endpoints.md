## Using REST

We use REST by navigating to a URL called an endpoint.

Given an endpoint `/menus/` that returns all the saved menus and a Spring server located at `localhost:8080`, we can send a GET request to `localhost:8080/menus/`, which will yield a response in JSON. It is also possible to give parameters.

## Endpoints

### Food service details

* Endpoint: `/foodservices`
* Method: GET
* Returns:

```
[
    {
        "id": 1,
        "name": "TTÜ Peahoone Söökla",
        "website": null,
        "lon": null,
        "lat": null,
        "menu_url": "http://www.daily.lv/download/?f=dn_daily_nadalamenuu_ttu_peahoone.pdf"
    },
    {
        "id": 2,
        "name": "TTÜ IT-maja Söökla",
        "website": null,
        "lon": null,
        "lat": null,
        "menu_url": "http://www.daily.lv/download/?f=dn_daily_nadalamenuu_ttu_it_maja.pdf"
    }
]
```

### Menu details

* Endpoint: `/foodservices/{foodservice-id}/menus/today`
* Method: GET
* Returns: (returns only EUR currency at the moment)

Example query: `/foodservices/1/menus/today`

```
{
    "id": 4,
    "date": "2018-03-22",
    "food_service": {
        "id": 1,
        "name": "TTÜ Peahoone Söökla",
        "menu_url": "http://www.daily.lv/download/?f=dn_daily_nadalamenuu_ttu_peahoone.pdf",
        "website": null,
        "lon": null,
        "lat": null
    },
    "menu_items": [
        {
            "id": 27,
            "name_et": "Porgandipüreesupp",
            "name_en": "Sweet potato puree soup with broccoli and curry",
            "price": 1.2,
            "currency": "EUR"
        },
        {
            "id": 28,
            "name_et": "Selge kalasupp",
            "name_en": "Fish soup",
            "price": 2,
            "currency": "EUR"
        }
    ]
}
```