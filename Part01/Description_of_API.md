# Foomatic Marketing Expansion API

## Description

The Marketing Expansion API is a strategic tool designed to support Foomatic's sales team as they explore new regional markets. When salespeople are working in a specific city, they need to identify high-potential cities in the surrounding area to maximize the efficiency of their marketing efforts. This API delivers automated ideas for neighbouring marketing targets, including with travel logistics. By integrating this data, Foomatic can ensure that their sales staff spends less time on manual trip planning and more time maintaining client connections, all while keeping fuel overhead predictable.

## Endpoints and Parameters 

* `GET /v1/territories/{city_name}/neighbors`
    * **Description**: Identifies potential marketing target cities within a specific range of the current city.
    * **Parameter 1**: `city_name`. The salesperson's current city (e.g. `winnipeg`). **Required.**
    * **Parameter 2**: `fuel_rate`. The current cost per liter used for expense forecasting. **Required.**
    * **Parameter 3**: `range`. The maximum searching distance in kilometers. **Optional** (defaults to 100km).
    * **Parameter 4**: `min_population`. Filters out cities below a certain size to ensure a worthwhile market. **Optional.**

<!-- EDIT: Swapped `fuel_rate` and `range` in order because `range` is optional -->

## Resources 

The API centers on the **Neighbor** resource. This object represents a potential expansion city and includes calculated logistics to help the salesperson decide if the trip is cost-effective.

```JSON
{
  "city_name": "Brandon",
  "distance_km": 214.0,
  "population": 51348,
  "travel_logistics": {
    "est_fuel_cost": 42.80,
    "drive_time_hours": 2.2
  },
  "market_priority": "high"
}
```

## Example
The following section is a sample request for a salesperson currently in Winnipeg who wants to see neighboring cities within 150km, filtered by a minimum population of 10,000 people and with a fuel rate of 1.65.

### Request

`GET /v1/territories/winnipeg/neighbors?range=150&fuel_rate=1.65&min_population=10000`

### Response
```JSON
{
  "city_name": "Winnipeg",
  "range": "150km",
  "fuel_rate": 1.65,
  "min_population": 10000,
  "results_found": 2,
  "neighbors": [
    {
      "city_name": "Steinbach",
      "distance_km": 65.2,
      "est_fuel_cost": 13.04
    },
    {
      "city_name": "Portage la Prairie",
      "distance_km": 85.5,
      "est_fuel_cost": 17.10
    }
  ]
}
```

<!-- 
  EDIT: Altered the response to match the parameters' names and changed 
  the description to better describe the inputs

  CRITICISM: The Neighbour resources in the response above should have the 
  same format as the one in the Resources section.
-->