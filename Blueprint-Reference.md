<!--
Here's all the pin icons:

![array-object](https://github.com/CAD97/ButtplugUnreal/assets/5992217/4b602693-bc09-4aca-9421-fc4b19374137) #00A8F4
![boolean](https://github.com/CAD97/ButtplugUnreal/assets/5992217/99f43929-c43b-41af-b5e8-d7f9069c2c9c) #AF0E0E
byte #016d63
class #5700b6
color #0057c6
![const](https://github.com/CAD97/ButtplugUnreal/assets/5992217/75bb035c-8d4f-4666-b6d0-29618c8d7b08)
![delegate](https://github.com/CAD97/ButtplugUnreal/assets/5992217/e342c177-8638-4d90-bf9c-e2f7f5c0dae4) #FF3B3B
enum #006e65
![exec](https://github.com/CAD97/ButtplugUnreal/assets/5992217/853343dd-4bdd-4fac-a41d-9e96bc768814)
float #2ef48f
![function](https://docs.unrealengine.com/5.3/Images/api_function_public.png)
integer #22e2ad
key #0158c7
linearcolor #0057c6
name #c77ff9
![object](https://github.com/CAD97/ButtplugUnreal/assets/5992217/80e3cdd3-c3f5-442d-b551-85ebce2b0ee8) #00A8F4
rotator #b0c6ff
![string](https://github.com/CAD97/ButtplugUnreal/assets/5992217/12b9155a-e624-49a5-8432-cc340d97fb6f) #FA01CF
struct #0057c5
text #e277a5
transform #f86f00
vector #fac426
--->

# ![object](https://github.com/CAD97/ButtplugUnreal/assets/5992217/80e3cdd3-c3f5-442d-b551-85ebce2b0ee8) Buttplug Subsystem (GameInstance Subsystem)

GameInstance subsystem implementing all interaction with the Buttplug protocol.

||||
|-|-|-|
|![string](https://github.com/CAD97/ButtplugUnreal/assets/5992217/12b9155a-e624-49a5-8432-cc340d97fb6f)|**ClientName**<br>String (ReadOnly)|The client name used to connect to the Buttplug server.|
|![string](https://github.com/CAD97/ButtplugUnreal/assets/5992217/12b9155a-e624-49a5-8432-cc340d97fb6f)|**ServerName**<br>String (ReadOnly)|The name of the connected Buttplug server.|
|![string](https://github.com/CAD97/ButtplugUnreal/assets/5992217/12b9155a-e624-49a5-8432-cc340d97fb6f)|**ServerAddress**<br>String (ReadOnly)|The address of the connected Buttplug server.|

## ![function](https://docs.unrealengine.com/5.3/Images/api_function_public.png) Async Start Client

Start the Buttplug client, connecting to a Buttplug server via websocket.

Target is Buttplug Subsystem

![EventGraph](https://github.com/CAD97/ButtplugUnreal/assets/5992217/89183cda-7354-44eb-ad8d-7d0815171d12)

### Inputs

||||
|-|-|-|
|![exec](https://github.com/CAD97/ButtplugUnreal/assets/5992217/853343dd-4bdd-4fac-a41d-9e96bc768814)|**In**<br>Exec||
|![object](https://github.com/CAD97/ButtplugUnreal/assets/5992217/80e3cdd3-c3f5-442d-b551-85ebce2b0ee8)|**Target**<br>Buttplug Subsystem||
|![string](https://github.com/CAD97/ButtplugUnreal/assets/5992217/12b9155a-e624-49a5-8432-cc340d97fb6f)|**Client Name**<br>String|The client name shown to the server (can include the tokens {GameName}, {AppName} or {BuildConfiguration}, which will be replaced)|
|![string](https://github.com/CAD97/ButtplugUnreal/assets/5992217/12b9155a-e624-49a5-8432-cc340d97fb6f)|**Server Address**<br>String|The websocket address to connect on.|

### Outputs

||||
|-|-|-|
|![exec](https://github.com/CAD97/ButtplugUnreal/assets/5992217/853343dd-4bdd-4fac-a41d-9e96bc768814)|**Succeeded**<br>Exec|Connection succeeded.|
|![exec](https://github.com/CAD97/ButtplugUnreal/assets/5992217/853343dd-4bdd-4fac-a41d-9e96bc768814)|**Connection Failed**<br>Exec|Connection failed.|
|![string](https://github.com/CAD97/ButtplugUnreal/assets/5992217/12b9155a-e624-49a5-8432-cc340d97fb6f)|**Error Message**<br>String|The error message if connection fails.|

## ![function](https://docs.unrealengine.com/5.3/Images/api_function_public.png) ![const](https://github.com/CAD97/ButtplugUnreal/assets/5992217/75bb035c-8d4f-4666-b6d0-29618c8d7b08) Get All Devices

All devices known to this client, including disconnected ones.

Target is Buttplug Subsystem

![EventGraph](https://github.com/CAD97/ButtplugUnreal/assets/5992217/56688057-9f74-4e56-8d78-9c8a41cc8b55)

### Inputs

||||
|-|-|-|
|![object](https://github.com/CAD97/ButtplugUnreal/assets/5992217/80e3cdd3-c3f5-442d-b551-85ebce2b0ee8)|**Target**<br>Buttplug Subsystem||

### Outputs

||||
|-|-|-|
|![array-object](https://github.com/CAD97/ButtplugUnreal/assets/5992217/4b602693-bc09-4aca-9421-fc4b19374137)|**Devices**<br>Array of Buttplug Device||

## ![function](https://docs.unrealengine.com/5.3/Images/api_function_public.png) ![const](https://github.com/CAD97/ButtplugUnreal/assets/5992217/75bb035c-8d4f-4666-b6d0-29618c8d7b08) Get Devices

The devices connected to this Buttplug server.

Target is Buttplug Subsystem

![EventGraph](https://github.com/CAD97/ButtplugUnreal/assets/5992217/444ca26c-1e49-43e1-b3cb-8da26f28f3fc)

### Inputs

||||
|-|-|-|
|![object](https://github.com/CAD97/ButtplugUnreal/assets/5992217/80e3cdd3-c3f5-442d-b551-85ebce2b0ee8)|**Target**<br>Buttplug Subsystem||

### Outputs

||||
|-|-|-|
|![array-object](https://github.com/CAD97/ButtplugUnreal/assets/5992217/4b602693-bc09-4aca-9421-fc4b19374137)|**Devices**<br>Array of Buttplug Device||

## ![function](https://docs.unrealengine.com/5.3/Images/api_function_public.png) ![const](https://github.com/CAD97/ButtplugUnreal/assets/5992217/75bb035c-8d4f-4666-b6d0-29618c8d7b08) Is Connected

Is the game connected to a Buttplug server?

Target is Buttplug Subsystem

![EventGraph](https://github.com/CAD97/ButtplugUnreal/assets/5992217/445976f9-789b-4462-b436-4379c9969fbe)

### Inputs

||||
|-|-|-|
|![object](https://github.com/CAD97/ButtplugUnreal/assets/5992217/80e3cdd3-c3f5-442d-b551-85ebce2b0ee8)|**Target**<br>Buttplug Subsystem||

### Outputs

||||
|-|-|-|
|![boolean](https://github.com/CAD97/ButtplugUnreal/assets/5992217/99f43929-c43b-41af-b5e8-d7f9069c2c9c)|**Return Value**<br>Boolean|Is the game connected to a Buttplug server?|

## ![delegate](https://github.com/CAD97/ButtplugUnreal/assets/5992217/e342c177-8638-4d90-bf9c-e2f7f5c0dae4) On Connected

Called after connecting to a Bluttplug server.

Target is Buttplug Subsystem

![EventGraph](https://github.com/CAD97/ButtplugUnreal/assets/5992217/312331e0-b58c-4b93-8e2a-8c6091020213)

### Inputs

||||
|-|-|-|
|![exec](https://github.com/CAD97/ButtplugUnreal/assets/5992217/853343dd-4bdd-4fac-a41d-9e96bc768814)|**In**<br>Exec||

## ![delegate](https://github.com/CAD97/ButtplugUnreal/assets/5992217/e342c177-8638-4d90-bf9c-e2f7f5c0dae4) On Device Added

Called whenever a device is added to the system.

Target is Buttplug Subsystem

![EventGraph](https://github.com/CAD97/ButtplugUnreal/assets/5992217/9c5f0c39-0aef-4925-b07c-60140473526d)

### Inputs

||||
|-|-|-|
|![exec](https://github.com/CAD97/ButtplugUnreal/assets/5992217/853343dd-4bdd-4fac-a41d-9e96bc768814)|**In**<br>Exec||
|![object](https://github.com/CAD97/ButtplugUnreal/assets/5992217/80e3cdd3-c3f5-442d-b551-85ebce2b0ee8)|**Device**<br>Device||

## ![delegate](https://github.com/CAD97/ButtplugUnreal/assets/5992217/e342c177-8638-4d90-bf9c-e2f7f5c0dae4) On Device Removed

Called whenever a device is removed from the system.

Target is Buttplug Subsystem

![EventGraph](https://github.com/CAD97/ButtplugUnreal/assets/5992217/92995fc0-6316-4aa8-a0d2-95fde833eeca)

### Inputs

||||
|-|-|-|
|![exec](https://github.com/CAD97/ButtplugUnreal/assets/5992217/853343dd-4bdd-4fac-a41d-9e96bc768814)|**In**<br>Exec||
|![object](https://github.com/CAD97/ButtplugUnreal/assets/5992217/80e3cdd3-c3f5-442d-b551-85ebce2b0ee8)|**Device**<br>Device||

## ![delegate](https://github.com/CAD97/ButtplugUnreal/assets/5992217/e342c177-8638-4d90-bf9c-e2f7f5c0dae4) On Disconnected

Called after disconnecting from a Buttplug server.

Target is Buttplug Subsystem

![EventGraph](https://github.com/CAD97/ButtplugUnreal/assets/5992217/56cfe3d2-05a5-45a7-9840-62877a1beb44)

### Inputs

||||
|-|-|-|
|![exec](https://github.com/CAD97/ButtplugUnreal/assets/5992217/853343dd-4bdd-4fac-a41d-9e96bc768814)|**In**<br>Exec||

## ![delegate](https://github.com/CAD97/ButtplugUnreal/assets/5992217/e342c177-8638-4d90-bf9c-e2f7f5c0dae4) On Scanning Finished

Called when the server device scanning times out.  
In reality, this event is usually only useful when working with systems that can only scan for a single device at a time.  
It should be assumed that StartScanning/StopScanning will be the main usage.

Target is Buttplug Subsystem

![EventGraph](https://github.com/CAD97/ButtplugUnreal/assets/5992217/8a1cce06-5372-4cec-a00d-dc0b3f95997b)

### Inputs

||||
|-|-|-|
|![exec](https://github.com/CAD97/ButtplugUnreal/assets/5992217/853343dd-4bdd-4fac-a41d-9e96bc768814)|**In**<br>Exec||

## ![function](https://docs.unrealengine.com/5.3/Images/api_function_public.png) Start Client

Start the Buttplug client, connecting to a Buttplug server via websocket.

Target is Buttplug Subsystem

![EventGraph](https://github.com/CAD97/ButtplugUnreal/assets/5992217/061687c0-3c4b-4dd3-b3a7-ed29ce25d664)

### Inputs

||||
|-|-|-|
|![exec](https://github.com/CAD97/ButtplugUnreal/assets/5992217/853343dd-4bdd-4fac-a41d-9e96bc768814)|**In**<br>Exec||
|![object](https://github.com/CAD97/ButtplugUnreal/assets/5992217/80e3cdd3-c3f5-442d-b551-85ebce2b0ee8)|**Target**<br>Buttplug Subsystem||
|![string](https://github.com/CAD97/ButtplugUnreal/assets/5992217/12b9155a-e624-49a5-8432-cc340d97fb6f)|**Client Name**<br>String|The client name shown to the server (can include the tokens {GameName}, {AppName} or {BuildConfiguration}, which will be replaced)|
|![string](https://github.com/CAD97/ButtplugUnreal/assets/5992217/12b9155a-e624-49a5-8432-cc340d97fb6f)|**Server Address**<br>String|The websocket address to connect on.|

### Outputs

||||
|-|-|-|
|![exec](https://github.com/CAD97/ButtplugUnreal/assets/5992217/853343dd-4bdd-4fac-a41d-9e96bc768814)|**Out**<br>Exec||

## ![function](https://docs.unrealengine.com/5.3/Images/api_function_public.png) Start Scanning

Client request to have the server start scanning for devices on all busses that it knows about.  
Useful for protocols like Bluetooth, which require an explicit discovery phase.

Target is Buttplug Subsystem

![EventGraph](https://github.com/CAD97/ButtplugUnreal/assets/5992217/45a7a5ec-0a18-48b3-8e10-b1519c8e5962)

### Inputs

||||
|-|-|-|
|![exec](https://github.com/CAD97/ButtplugUnreal/assets/5992217/853343dd-4bdd-4fac-a41d-9e96bc768814)|**In**<br>Exec||
|![object](https://github.com/CAD97/ButtplugUnreal/assets/5992217/80e3cdd3-c3f5-442d-b551-85ebce2b0ee8)|**Target**<br>Buttplug Subsystem||

### Outputs

||||
|-|-|-|
|![exec](https://github.com/CAD97/ButtplugUnreal/assets/5992217/853343dd-4bdd-4fac-a41d-9e96bc768814)|**Out**<br>Exec||

## ![function](https://docs.unrealengine.com/5.3/Images/api_function_public.png) Stop Scanning

Client request to have the server stop scanning for devices.  
Useful for protocols like Bluetooth, which may not timeout otherwise.

Target is Buttplug Subsystem

![EventGraph](https://github.com/CAD97/ButtplugUnreal/assets/5992217/9369bb13-38db-46ae-8041-175ff6d8ff78)

### Inputs

||||
|-|-|-|
|![exec](https://github.com/CAD97/ButtplugUnreal/assets/5992217/853343dd-4bdd-4fac-a41d-9e96bc768814)|**In**<br>Exec||
|![object](https://github.com/CAD97/ButtplugUnreal/assets/5992217/80e3cdd3-c3f5-442d-b551-85ebce2b0ee8)|**Target**<br>Buttplug Subsystem||

### Outputs

||||
|-|-|-|
|![exec](https://github.com/CAD97/ButtplugUnreal/assets/5992217/853343dd-4bdd-4fac-a41d-9e96bc768814)|**Out**<br>Exec||

# ![object](https://github.com/CAD97/ButtplugUnreal/assets/5992217/80e3cdd3-c3f5-442d-b551-85ebce2b0ee8) Buttplug Device

(TODO: docs)

# ![object](https://github.com/CAD97/ButtplugUnreal/assets/5992217/80e3cdd3-c3f5-442d-b551-85ebce2b0ee8) Buttplug Feature

(TODO: docs)
