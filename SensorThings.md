Ideas for an efficient lightweight implementation of SensorThings:

- Use only Olingo query parser

- Fetch objects one by one from OSH storage or sensor module map to JsonObject

- For each JsonObject, apply $select and $filter. Return false if object should be skipped.

- Serialize objects using GSON once $skip value is reached and until $top is reached 


