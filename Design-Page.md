Model: app/Design.php, app/DesignTranslation.php

Route: design/{id}

## Price

Database columns: price, currency, eur_price

Support custom currency and price in EUR will be automatically generated upon rates at that time. Most of our designers are from European countries and use euro as currency. Note the eur_price is not always up-to-date. It is only used for comparing and reference.

## Options

### Use tables

Table `option` and model `Option`:

Name      | Type    | Values
----------|---------|--------
id        | INT     |
design_id | INT     |
type      | VARCHAR | color, size, material, custom

Table `option_translation`:

Name      | Type    | Values
----------|---------|--------
id        | INT     |
option_id | INT     |
lang      | VARCHAR |
name      | VARCHAR |

Table `option_value` and model `OptionValue`:

Name      | Type         | Values
----------|--------------|--------
id        | INT          |
option_id | INT          |
image_id  | INT          |
design_id | INT          | If this option link to another design
price_add | DECIMAL(8,2) | Add or sub from base price 3.00, -5.99
value     | VARCHAR      | Color: #88f7d3

Table `option_value_translation`:

Name            | Type    | Values
----------------|---------|--------
id              | INT     |
option_value_id | INT     |
lang            | VARCHAR |
name            | VARCHAR |

### Use JSON

Database column: options

Options are stored as JSON. We provide 3 most often used options: color, size, material. Color and size options are useful for clothing. Material option is useful in jewelry.

Example JSON:

```json
{
    "color": {
        "options": [
            {
                "name": "Yaaa Red",
                "image_id": 187,
                "price_add": 0,
                "translations": {
                    "zh": "很红",
                    "de": "Yaaa Rot",
                }
            },
            {
                "name": "Baaa Blue",
                "image_id": 188,
                "price_add": 7.99,
                "translations": {
                    "zh": "很蓝",
                    "de": "Yaaa Blau",
                }
            },
            {
                "name": "Hooo Green",
                "image_id": 189,
                "price_add": 0,
                "translations": {
                    "zh": "很绿",
                    "de": "Hooo Grün",
                }
            },
        ]
    },
    "size": {
        "options": [
            {
                "name": "XXL"
            },
            {
                "name": "XL"
            },
            {
                "name": "L"
            },
            {
                "name": "M"
            }
        ]
    }
}
```