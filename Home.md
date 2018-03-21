Welcome to the SwingTest wiki!

GET /files/price
===
##### Return pdf file with prices

GET /order
===
##### Return all orders from database

POST /order 
===
##### Compose order from smallest packages to biggest and saving it to database
Request body
```
{
    [
      { "id": "ID-1", "weight": 345 },
      { "id": "OTHER-ID-2", "weight": 500 },
      { "id": "CLIENT-ID-3", "weight": 300 }
    ]
}
```
