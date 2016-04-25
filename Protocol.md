**DRAFT**

Note: GameOverseer is still in-development and its protocol may change.

Data sent and received is expected to be in JSON, in the following form:

``` json
 {"channel":"channel_name", "mode":"mode", "data":{"x":32, "y":12}}
```

A Service registers with the ChannelManager that it handles 
* **channel**: ChannelManager routes `channel_name` to the Service that registered to handle that `channel_name`
* **mode**: Handling information. Can be a method to be called or meta-data for the Service to process the data correctly
* **data**: The payload. Any data may go here