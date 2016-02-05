### Proposed topic structure to send SWE metadata and data streams through MQTT

To register new sensor/producer, client sends message with SensorML
description (including valid outputs and params descriptions) to:
{producer_id}/info

It then sends data to
{producer_id}/output/{output_name}/data

Metadata can then be retrieved on:
producers/list -> list of all registered producer UIDs
{producer_id}/info -> SensorML description (retained)
{producer_id}/foi -> feature of interest (retained)
{producer_id}/status -> on/off? (retained)

Data can be retrieved on:
{producer_id}/out/{output_name}/def -> output SWE Common description (retained)
{producer_id}/out/{output_name}/data -> output data records

Command streams can be subscribed to on:
{producer_id}/cmd/{input_name}/def -> command SWE Common description (retained)
{producer_id}/cmd/{input_name}/data -> command data records

Commands can also be sent to client device even if not subscribed
In this case producer_uid is ommited from device?

For sensor networks, the network as a whole must be registered first at
networks/register

Sensors in the network can be pre-registered automatically if they are listed
in the network SensorML description. New nodes can be registered later by sending
their own SensorML description to  
{network_id}/register
 
Then an additional node_id is used to select a particular node in the network.
This allows using wilcard to subcribe to the whole network.
{network_id}/{node_id}/info
{network_id}/{node_id}/status
