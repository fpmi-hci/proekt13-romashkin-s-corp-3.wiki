# `Web Api`

![](https://github.com/fpmi-hci/proekt13-romashkin-s-corp-3/blob/main/images/Swagger/swagger.png)
___
## `FOOD`
## `Get all foods`
### Request sample
```console
curl -X GET $URL/api/foods
```
### Response sample
200 OK:
```json
{
  "1": {
     "id" : 1
     "food_name" : "A",
     "food_star" : "A",
     "food_discount" : "1200",
     "food_status" : "VARCHAR(255)",
     "food_type" : "VARCHAR(255)",
     "food_category" : "VARCHAR(255)",
     "food_src" : null
   },
 "2": {
     "id" : 2
     "food_name" : "b",
     "food_star" : "b",
     "food_discount" : "400",
     "food_status" : "VARCHAR(255)",
     "food_type" : "VARCHAR(255)",
     "food_category" : "VARCHAR(255)",
     "food_src" : null
   },
}
```
## `Get foods by Id`
### Request sample
```console
curl -X GET $URL/api/foods/:id
```
### Response sample
200 OK:
```json
{
     "id" : 1,
     "food_name" : "A",
     "food_star" : "A",
     "food_discount" : "1200",
     "food_status" : "VARCHAR(255)",
     "food_type" : "VARCHAR(255)",
     "food_category" : "VARCHAR(255)",
     "food_src" : null
}
```
## create Food
router.post("/api/foods", createFood);

```console
curl -X POST $URL/api/foods
-H "Content-Type: application/json" 
-d "{"id" : 1,
     "food_name" : "A",
     "food_star" : "A",
      "token":"someToken"}"
```