# **Object Data Model**

There are a number of different key objects in the Dronuts system. These are outlined below.

## Customer
 
    {
        "customer_id" :    int,        // Unique integer id
        "first_name" :     string,
        "last_name" :      string,
        "email" :          string,
        "phone_number" :   string,
        "password" :       string,    // Salted, hashed password.
        "addresses":       [Location] // Reference to LOCATION objects
    } 

### Example Customer

    {
        "customer_id" :     12,
        "first_name":       "Riccardo",
        "last_name":        "Santoni",
        "email":            "rsantoni@andrew.cmu.edu",
        "phone_number":     "415-509-2866",
        "password":         "735ed12abec12bdcb42b",
        "addresses":        [
                                {
                                    "location_id":         12,
                                    "street":              "5350 beeler street",
                                    "city":                "Pittsburgh",
                                    "state":               "PA",
                                    "zipcode":             "15217",
                                }
                            ]
    }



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
