## Using REST

We use REST by navigating to a URL called an endpoint.

Given an endpoint `/foodservices/` that returns all the saved menus and a Spring server located at `localhost:8080`, we can send a GET request to `localhost:8080/foodservices/`, which will yield a response in JSON. It is also possible to give parameters.

**NB! Every endpoint requires a GET parameter "lang" with the value being a supported language identifier in order to display the names in the correct language!**

Supported language identifiers are currently:
* "en" - English
* "et" - Estonian

## Endpoints

### `/foodservices`
* Method: GET
* Example query: `/foodservices?lang=en`
* Returns: A list of all food services along with their full info, but without menus.
* Structure:

```
[
    {
        "id": 1,
        "website": null,
        "lon": null,
        "lat": null,
        "open_today": true,
        "open_time": "09:15",
        "close_time": "10:15",
        "name": "U01 cafeteria"
        "menu_url": "http://www.daily.lv/download/?f=dn_daily_nadalamenuu_ttu_peahoone.pdf"
    },
    {
        "id": 2,
        "website": null,
        "lon": null,
        "lat": null,
        "open_today": false,
        "open_time": null,
        "close_time": null,
        "name": "IT-building cafeteria",
        "menu_url": "http://www.daily.lv/download/?f=dn_daily_nadalamenuu_ttu_it_maja.pdf"
    }
]
```

### `/foodservices/{foodservice-id}/menus/today`
* Method: GET
* Example query: `/foodservices/1/menus/today?lang=et`
* Returns: the menu of today for the given foodservice-id.
* Structure:

```
{
    "id": 4,
    "date": "2018-03-22",
    "food_service": {
        "id": 1,
        "name": "Peahoone söökla"
        "open_today": true,
        "open_time": "09:15",
        "close_time": "10:15",
        "menu_url": "http://www.daily.lv/download/?f=dn_daily_nadalamenuu_ttu_peahoone.pdf",
        "website": null,
        "lon": null,
        "lat": null
    },
    "menu_items": [
        {
            "id": 27,
            "name": "Porgandipüreesupp"
            "price": 1.2,
            "currency": "EUR",
            "vegetarian": true
        },
        {
            "id": 28,
            "name": "Selge kalasupp"
            "price": 2,
            "currency": "EUR",
            "vegetarian": false
        }
    ]
}
```

### `/menus/filter/{max-price}`
* Method: GET
* Example queries `/menus/filter/2.3/?lang=en`, `/menus/filter/2,3?lang=en`
* Returns: a list of all menus of today that have at least one menu item that costs less than or equal to the given max price. 
* Menu items in the menus are displayed only if their price is less than or equal to the given max price.
* The menu items are sorted according to price, ascending.
* Decimals will not work without a slash at the end. For example /menus/filter/2.3 will be interpreted as max-price == "2", not "2.3". So, use "/menus/filter/2.3/" instead for decimal proofing.
* All commas (",") are replaced with periods (".") in the input, so commas can be used as well.
* Structure:

```
[
    {
        "id": 4,
        "date": "2018-03-29",
        "menu_items": [
            {
                "id": 25,
                "name": "Sweet pea creamy soup",
                "price": 1.2,
                "currency": "EUR",
                "vegetarian": true
            },
            {
                "id": 26,
                "name": "Asian chicken-noodle soup",
                "price": 2,
                "currency": "EUR",
                "vegetarian": false
            }
        ],
        "food_service": {
            "id": 1,
            "name": "U01 cafeteria",
            "open_today": true,
            "open_time": "09:15",
            "close_time": "10:15",
            "website": null,
            "lon": null,
            "lat": null,
            "menu_url": "http://www.daily.lv/download/?f=dn_daily_nadalamenuu_ttu_peahoone.pdf"
        }
    }
]
```

### `/menus/vege`
* Method: GET
* Example query: `/menus/vege?lang=et`
* Returns: a list of all menus of today that have at least one menu item that is vegetarian.
* Menu items in the menus are displayed only if they are vegetarian.
* The menu items are sorted according to price, ascending.
* Structure:

```
[
    {
        "id": 438,
        "date": "2018-05-10",
        "menu_items": [
            {
                "id": 3037,
                "currency": "EUR",
                "price": 1.2,
                "vegetarian": true,
                "name": "Gazpacho"
            },
            {
                "id": 3043,
                "currency": "EUR",
                "price": 2.9,
                "vegetarian": true,
                "name": "Klassikaline ratatouille"
            },
            {
                "id": 3044,
                "currency": "EUR",
                "price": 2.9,
                "vegetarian": true,
                "name": "Kapsašnitsel juustuga"
            }
        ],
        "food_service": {
            "id": 1,
            "website": null,
            "lon": null,
            "lat": null,
            "open_today": true,
            "open_time": "08:30",
            "close_time": "16:30",
            "name": "Peahoone söökla",
            "menu_url": "http://www.daily.lv/download/?f=dn_daily_nadalamenuu_ttu_peahoone.pdf"
        }
    }
]
```