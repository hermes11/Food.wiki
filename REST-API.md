`GET /rateIngredients.json?include=tomatoes,apples,water,lemons&exclude=sugar,poison,alcohol`

#### Response
```javascript
{
    "request"  : {
        "include" : ["tomatoes","apples","water","lemons"],
        "exclude" : ["sugar","poison","alcohol"]
    },
    "ratings" : {
        "health"   : 1.0,
        "diabetes" : 0.5,
        "tasty"    : 0.1
    }
}
```