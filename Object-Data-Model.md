# **Object Data Model**

There are a number of different key objects in the Dronuts system. These are outlined below.

## Customer
`
{
  "customer_id" : // int
}
`

## Employee
`
{
  "employee_id" : int, // UNIQUE
  "password" : string, // Hashed password, salted
  "employee_fullName": string,
  
}
`
###### Employee example
`
{
    "employee_id" : 1432,
    "password" : a12skdi8Ehd
    "employee_firstName" : John Smith,
}
`


## Drone
`
{
  "drone_id" : int, //UNIQUE
  "battery_life": int,
  "drone_location": [string] //Reference to LOCATION objects
  "drone_orderId": int, //Reference to the id number of a specific order 
}
`

###### Drone example