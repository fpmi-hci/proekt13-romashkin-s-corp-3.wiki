# `Web Api`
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
# USER
## get all user
router.get("/api/users/:email", showAUser);
## create account
router.post("/api/users/", createAccount);
CART
## add to cart
router.post("/api/cartItem", addItems);
## get a item in cart
router.get("/api/cartItem/:user_id/:food_id", getItem);
## Booking
router.post("/api/booking", createBooking);
## Bill Details
router.post("/api/billdetails", createBillDetails);
router.get("/api/billdetails/:id", getBillDetailsById);
## Bill Status
router.get("/api/billstatus/new", showNewestStatusId);
router.put("/api/billstatus/paid/:id", updateBillPaid);
router.put("/api/billstatus/cancel/:id", cancelBillStatus);

