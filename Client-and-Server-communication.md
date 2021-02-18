### Json request from client to server
- Request type: POST

Request data: 
```json
{
    "age": 10,
    "parity": 2,
    "gdm": true,
    "congenital": false,
    "stillbirth": false,
    "miscarriage": false,
    "preterm": true,
    "macrosomia": true,
    "height": 172,
    "weight": 81,
    "white": true,
    "family_diabetes": false,
    "polycystic": true,
    "blood_pressure_family": true,
    "blood_pressure_not_family": false,
    "diet_not_varied": true,
    "diet_sugar": true,
    "diet_processed_meat": false,
    "diet_whole_grain": false,
    "diet_diary": true,
    "diet_vitamin_d": true,
    "activity_walking_minute": false,
    "activity_vigorous": false,
    "activity_stairs": false
}
```

### Response from server to client

The response from server is based on the criteria found in [[on risk calculation page|Risk-Score-Calculations]].