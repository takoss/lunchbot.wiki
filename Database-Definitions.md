We follow the **[SQL Style Guide](http://www.sqlstyle.guide)**.

## food_services
| Column | Data type | Description |
| --- | --- | --- |
| id | integer |  |
| name | string |  |
| menu_url | string |  |
| website | string |  |
| lon | string |  |
| lat | string |  |

## menus
| Column | Data type | Description |
| --- | --- | --- |
| id | integer |  |
| food_service_id | integer |  |
| date | binary (LocalDate) |  |

## menu_items
| Column | Data type | Description |
| --- | --- | --- |
| id | integer |  |
| menu_id | integer |  |
| name_et | string |  |
| name_en | string |  |
| price | decimal |  |
| currency | string |  |
