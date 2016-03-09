### Proposed topic structure to exchange SWE metadata and data streams via MQTT

To register new sensor/producer, client sends message with SensorML
description (including valid UID, outputs and params descriptions) to:
```
producers/register
```

Sensor metadata can then be updated and received on
```
producers/list -> list of all registered producer UIDs (retained)
{producer_id}/info -> SensorML description (retained)
{producer_id}/foi -> feature of interest (retained)
{producer_id}/status -> on/off? (retained)
```

Measurement data can be sent and received on
```
{producer_id}/out/{output_name}/def -> output SWE Common description (retained)
{producer_id}/out/{output_name}/data -> output data records (retained)
```

Command streams can be sent and received on:
```
{producer_id}/in/{input_name}/def -> command SWE Common description (retained)
{producer_id}/in/{input_name}/data -> command data records (retained)
```

For sensor networks, the network as a whole must be registered first as a regular producer, then sensors in the network can be pre-registered automatically if they are listed in the network SensorML description. New nodes can be registered later by sending their own SensorML description to:
```
{producer_id}/nodes/register
```

List of network nodes can be obtained on
```
{producer_id}/nodes/list -> list of all registered nodes UIDs (retained)
```

Then an additional node_id is used to select a particular node in the network.
This allows using wilcard to subcribe to the whole network.
```
{producer_id}/{node_id}/info
{producer_id}/{node_id}/foi
{producer_id}/{node_id}/status
```


#### What about topics for filtered streams?
-> define rules for naming topics for filtered streams