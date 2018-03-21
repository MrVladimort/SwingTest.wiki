Welcome to the SwingTest wiki!

###To run application you need to provide a few env variables and install MongoDB on your computer
Example: PORT=3000 DB_HOST=localhost DB_PORT=27017 DB_COLLECTION=swingtest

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
