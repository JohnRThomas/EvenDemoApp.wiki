# Even Realities G1 BLE Protocol

This doc aims to outline the BLE protocol for the Even Realities G1. The G1 operates with two BLE radios, one for the left arm and one for the right. Some commands need to be sent individually to both arms and some are only sent to one arm. Each radio operates as a stream of packets using the Nordic BLE UART.

# Firmware Links

v1.4.5: [https://cdn.evenreal.co/firmware/61e29fec9417f65fe7b2fe103825db8f.zip](https://cdn.evenreal.co/firmware/61e29fec9417f65fe7b2fe103825db8f.zip)  
v1.5.0: [https://cdn.evenreal.co/firmware/41bcb137ef9159b92fcd51bbcf68d48d.zip](https://cdn.evenreal.co/firmware/41bcb137ef9159b92fcd51bbcf68d48d.zip)  
v1.5.2: [https://cdn.evenreal.co/firmware/3d96374fe8f63a1ad30727772e66537b.zip](https://cdn.evenreal.co/firmware/3d96374fe8f63a1ad30727772e66537b.zip)  
v1.5.6: [https://cdn.evenreal.co/firmware/3adb8ebbd35c2343409d6d0c9fe6cbb9.zip](https://cdn.evenreal.co/firmware/3adb8ebbd35c2343409d6d0c9fe6cbb9.zip)  
v1.6.3: [https://cdn.evenreal.co/firmware/d9b6364bc1c054deeefca3cc3180e6bc.zip](https://cdn.evenreal.co/firmware/d9b6364bc1c054deeefca3cc3180e6bc.zip) 

# Generic Command Response {#generic-command-response}

Many commands will simply respond with a generic success/failure message. The header will repeat the command id back, and one additional byte which will be either success or failure. This is recorded here and referenced by all commands that operate this way to avoid duplicating the same response for all such messages.

### Response

| Command | Subcommand | Description |
| :---- | :---- | :---- |
| `XX` | `C9` | `Success` |
| `XX` | `CA` | `Failure` |
| `XX` | `CB` | `Continue data` |

# Commands

Commands are messages the App can send to the glasses. The glasses may optionally respond.

## Control

Commands that send one off information to the glasses for them to act on.

### Microphone Control (0x0E)

	enable:  
    	0: Disable the MIC (turn off sound pickup).  
    	1: Enable the MIC (turn on sound pickup).

#### Response

	Command: 0x0E  
	rsp\_status (Response Status):  
    	0xC9: Success  
    	0xCA: Failure  
	enable:  
    	0: MIC disabled.  
    	1: MIC enabled.

### Send Quick Note (0x1E)

TODO  

### Send Bitmap (0x15)

TODO

### Send Heartbeat (0x25)

Needs to be sent periodically to keep the device connected. Disconnection happens after 32 seconds, so send it every 28-30 seconds. The heartbeat sequence is unique to heartbeats and is different from the global sequence number. 

| Command | HB Sequence |
| :---- | :---- |
| `25` | `00~FF` |

### Send Unpair (0x47)

### Send Notification (0x4B)

Send a notification to the glasses. Send to **left** arm. [Response is generic](#generic-command-response).

| Command | Pad? | Chunk Count | Chunk | Payload (JSON) (Max size 180 bytes) |
| :---- | :---- | :---- | :---- | :---- |
| `4B` | `00` | `01~FF` | `00~FF` | `{"ncs_notification":{"msg_id":16,"action":0,"app_identifier":"nodomain.freeyourgadget.gadgetb","title":"Test notification","subtitle":"","message":"This is a test notification from Gadgetbridge","time_s":1749606217,"date":"2025-06-10 18:43:37","display_name":"Gadgetbridge"}}` |

### Clear Notification (0x4C)

Clear a notification on the glasses. Send to **left** arm. [Response is generic](#generic-command-response).

| Command | Payload (32-bit msg id) |
| :---- | :---- |
| `4C` | 00 00 00 1b |

### Set MTU (0x4D)

Sets the Device BLE MTU value. This should match the setting requested from the host OS ble stack. [Response is generic](#generic-command-response).

| Command | MTU value  |
| :---- | :---- |
| `4D` | `FB (251)` |

### Send Text (0x4E)

    	byte\[\] textBytes \= text.getBytes();  
    	ByteBuffer buffer \= ByteBuffer.allocate(9 \+ textBytes.length);  
    	buffer.put((byte) 0x4E);  
    	buffer.put((byte) (currentSeq++ & 0xFF));  
    	buffer.put((byte) 1);  
    	buffer.put((byte) 0);  
    	buffer.put((byte) screenStatus);  
    	buffer.put((byte) 0);  
    	buffer.put((byte) 0);  
    	buffer.put((byte) currentPage);  
    	buffer.put((byte) totalPages);  
    	buffer.put(textBytes);

### Send Dashboard Lock (0x50)

TODO

### Send Clear Screen (0x18)

Clears the screen of bitmaps.
TODO

## Getters

Commands that request information from the glasses

### Get Glasses Device State (0x22)

\_observeGlassInfo data \= 22 0a 00 00 01 00 01 00 04 00  
\[dashboard\] |  \_observeGlassInfo unread:0 lowPower:true combine:DashboardCombineMode.full widget:DashboardMainWidgetMode.handOutMap index:0

Sets the global sequence. Sent periodically to the right lens.

| Header | Pad | Sequence | ?? |
| :---- | :---- | :---- | :---- |
| `22 05` | `00` | `00-FF` | `01` |

#### Response

| Header | Pad | Sequence | ?? | ?? | ?? |
| :---- | :---- | :---- | :---- | :---- | :---- |
| `22 05` | `00` | `00-FF` | `01` | `00` | `01` |

### Get Brightness Settings  (0x29)

Fetches the current screen brightness. Send to the **right** arm.

| Command |
| :---- |
| `29` |

#### Response

| Header | ?? | Brightness Value | Auto brightness Enabled |
| :---- | :---- | :---- | :---- |
| `29` | `65` | `00~2A` | `00 / 01` |

### Get Anti Shake Settings (0x2A)

TODO

### Get Silent Mode Settings and Glasses State (0x2B)

There seems to be additional info in this, I’m not sure what it is though.  Send to **Both** arms.

| Command |
| :---- |
| `2B` |

#### Response

| Header | ?? | Silent Enabled | State Code |
| :---- | :---- | :---- | :---- |
| `2B` | `69` | `0C (true) / 0A (false)` | `XX` |

These codes are the same sent with the F5 device events.

| Code | State |
| :---- | :---- |
| `06` | `Glasses worn` |
| `07` | `Glass not worn` |
| `08` | `Glass in case, lid open` |
| `0A` | `Glasses in case, lid closed` |
| `0B` | `Glasses in case, lid closed, case plugged in` |

### Get Battery State (0x2C 01\)

Send and the device should respond with a battery info packet

| Command | Subcommand |
| :---- | :---- |
| `2C` | `01` |

#### Response

| Header | ? | Battery Percentage | ? |
| :---- | :---- | :---- | :---- |
| `2C` | `66 ?` | `00~64` | `In case, arms closed, charging, voltage L 00 e6 5d 24 00 00 00 01 04 05 00000000000000 R 64 ef(f0) 80 19(18) 01 04 05 01 04 05 00000000000000` |

### Get Firmware/Software Information (0x2C 02\)

TODO

### Get MAC Address Information (0x2D)

TODO

### Get App Whitelist Settings (0x2E)

TODO

### Get Headup Activation Angle Settings (0x32)

Send to the **right** arm.

| Command |
| :---- |
| `32` |

#### Response

| Header | Success | Angle |
| :---- | :---- | :---- |
| `32` | `C9` | `00~42` |

### Get Glasses Serial Number Information (0x33)

Fetches the Serial number of the individual lens.

| Command |
| :---- |
| `33` |

#### Response

Response is ASCII

| Header | Magic | ASCII Payload |
| :---- | :---- | :---- |
| `33 (3)` | `33 (3)` | `47 31 52 31 45 4b 54 30 39 39 03` |

### Get Device Serial Number Information (0x34)

Fetched the Serial number of the Glasses.

| Command |
| :---- |
| `34` |

#### Response

Response is ASCII

| Header | Magic | Frame Type | Frame Color | ID |
| :---- | :---- | :---- | :---- | :---- |
| `34 (4)` | `34 (4)` | `SXXX` | `LXX` | `LXXXXXX` |

The serial number can be fetched from the BLE Scan Result object. For example:`S110LAAL103842`  
The first 4 characters indicate the frame shape.

| Frame | Code | Description |
| :---- | :---- | :---- |
| `S100` | `A` | `Round` |
| `S110` | `B` | `Square` |

The next 3 characters indicate the color of the frames.

| Color | Code | Description |
| :---- | :---- | :---- |
| `LAA` | `Grey1` | `Grey` |
| `LBB` | `Brown1` | `Brown` |
| `LCC` | `Green1` | `Green` |

### Get ESB Channel Information (0x35)

The two lenses communicate using ESB. This lists the ESB channel they are talking on.  

TODO

### Get ESB Channel Notification Count Information (0x36)

TODO  

### Get Time Since Boot (0x37)

Fetches the time since boot from the device in seconds.

| Command |
| :---- |
| `37` |

#### Response

| Header | Payload | ??? |
| :---- | :---- | :---- |
| `37` | `49 1a 00 00` | `00 / 01` |

### Get Apple Notification Center Service Settings (0x38)

TODO

### Get System Status (0x39)

TODO

### Get Wear Detection Settings (0x3A)

| Command |
| :---- |
| `3A` |

#### Response

| Header | Success | Silent Enabled |
| :---- | :---- | :---- |
| `3A` | `C9` | `00 / 01` |

### Get Display Settings (0x3B)

Fetches the current screen height and depth values. Send to the **right** arm.

| Command |
| :---- |
| `3B` |

#### Response

| Header | Success | Height | Depth |
| :---- | :---- | :---- | :---- |
| `3B` | `C9` | `00~08` | `01~09` |

### Get Message Stay Time Settings (0x3C)

Fetches the current screen height and depth values. Send to the **left** arm.

| Command |
| :---- |
| `3C` |

#### Response

| Header | Success | Enabled | Timeout |
| :---- | :---- | :---- | :---- |
| `3C` | `C9` | `00 / 01` | `00~FF` |

### Get Language Settings (0x3D)

TODO

### Get Buried Point Data (0x3E)

Fetch buried point data, which is essentially user usage tracking: [https://www.php.cn/faq/446290.html](https://www.php.cn/faq/446290.html) 

| Command |
| :---- |
| `3E` |

#### Response

| Header | Success | Payload (197 bytes ?) |
| :---- | :---- | :---- |
| `3E` | `C9` | `Example censored as it may contain private data.` |

### UNKNOWN (0x3F 0x05/0x06)

TODO

### Get Audio Recording (0xF1)

* Command: 0xF1  
* seq (Sequence Number): 0\~255  
* data (Audio Data): Actual MIC audio data being transmitted.

#### **Field Descriptions**

* seq (Sequence Number):  
  * Range: 0\~255  
  * Description: This is the sequence number of the current data packet. It helps to ensure the order of the audio data being received.  
* data (Audio Data):  
  * Description: The actual audio data captured by the MIC, transmitted in chunks according to the sequence.

#### **Example**

* Command: 0xF1, with seq \= 10 and data \= \[Audio Data\]  
* Description: This command transmits a chunk of audio data from the glasses' MIC, with a sequence number of `10` to maintain packet order.

## Setters

Commands that set persistent information or configuration on the glasses.

### Set Brightness Settings (0x01)

Adjust the brightness level or enable/disable auto brightness. Send to **right** arm. [Response is generic](#generic-command-response).

| Command | Brightness | Auto |
| :---- | :---- | :---- |
| `01` | `00~2A` | `00 / 01` |

### Set Silent Mode Settings (0x03)

This will activate or deactivate the silent mode of the glasses. Send to **both** arms. [Response is generic](#generic-command-response).

| Command | Subcommand | Description |
| :---- | :---- | :---- |
| `03` | `0C` | `Silent Mode On` |
| `03` | `0A` | `Silent Mode Off` |

### Set Notification App Settings (0x04)

Send over the config for notifications. This has JSON with some booleans and an allow list for which apps to display notifications for. Send to **left** arm. [Response is generic](#generic-command-response).

| Command | Chunk Count | Chunk | Payload (JSON) (Max size 180 bytes) |
| :---- | :---- | :---- | :---- |
| `04` | `01~FF` | `00~FF` | `{"calendar_enable":true, "Call_enable":true, "Msg_enable":true, "Ios_mail_enable":true, "app":{   "List":[     {"id":"com.app",      "name":"App Name"}, ...],   “enable”:true }` |

### Set Dashboard Settings (0x06)

Send settings to control the dashboard. The length includes full packet length, including the command, length, pad and sequence in addition to the payload. Subcommands are listed below with their payloads.

| Command | Length | Pad | Sequence | Payload |
| :---- | :---- | :---- | :---- | :---- |
| `06` | `XX` | `00` | `FF` | `XX XX XX XX ...` |

#### Set Time and Weather

| Subcommand | Epoch Time 32bit (s) | Epoch Time 64bit (ms) | Weather Icon ID | Temp C | C/F | 24H/12H |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| `01` | `XX XX XX XX` | `XX XX XX XX XX XX XX XX` | `01-10` | `XX` | `00/01` | `00/01` |

###### *Weather Icon IDs*

| Icon ID | Description |
| :---- | :---- |
| `00` | `None` |
| `01` | `Night` |
| `02` | `Clouds` |
| `03` | `Drizzle` |
| `04` | `Heavy Drizzle` |
| `05` | `Rain` |
| `06` | `Heavy Rain` |
| `07` | `Thunder` |
| `08` | `Thunder Storm` |
| `09` | `Snow` |
| `0A` | `Mist` |
| `0B` | `Fog` |
| `0C` | `Sand` |
| `0D` | `Squalls` |
| `0E` | `Tornado` |
| `0F` | `Freezing` |
| `10` | `Sunny` |

#### Set Dashboard Mode

Set the dashboard mode, currently has three modes: minimal, dual, full

| Subcommand | Mode ID | Secondary Pane ID |
| :---- | :---- | :---- |
| `06` | `00~02` | `00~05` |

###### *Dashboard Mode IDs*

| Mode ID | Description |
| :---- | :---- |
| `00` | `Full` |
| `01` | `Dual` |
| `02` | `Minimal` |

###### *Secondary Pane IDs*

Only respected on Full or Dual Mode

| Secondary Pane ID | Description |
| :---- | :---- |
| `00` | `Notes` |
| `01` | `Stock (graph)` |
| `02` | `News` |
| `03` | `Calendar` |
| `04` | `Map` |
| `05 +` | `Empty` |

##### Response

The response repeats back the sequence 

| Command | Request Length | Pad | Sequence | Subcommand | Payload |
| :---- | :---- | :---- | :---- | :---- | :---- |
| `06` | `07` | `00` | `00-FF`  | `XX` | `XX XX` |

#### Send Dashboard Data

###### *Send Notes*

TODO

###### *Send Stock*

TODO

###### *Send News*

TODO

###### *Send Calendar*
TODO

###### *Send Map*

TODO

*Send Map Arrow Data*

TODO

##### 

### Set Teleprompter Text (0x09)

TODO

### Set Navigation Info (0x0A)

TODO

### Set Head Up Angle Settings (0x0B)

Sets the angle at which the display turns on when the wearer looks up. Send to the **right** arm. [Response is generic](#generic-command-response)

| Header | Angle | Level? |
| :---- | :---- | :---- |
| `0B` | `00~3C` | `01 ?` |

#### Response

| Header | Success |
| :---- | :---- |
| `0B` | `C9/CA` |

### Set Display Settings (0x26)

#### Height and Depth

Control the display’s height and depth. Must be called twice, first with the preview bit set to 1, and then a few seconds later with the bit set 0\. The glasses will stay on permanently until the preview=0 command is sent, or if the preview=1 is not sent, the glasses will reject the setting. The packet size of 08 seems to indicate it is a height+depth packet.

| Header | Packet size | Pad | Seq | ?? | Preview | Height | Depth |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| `26` | `08` | `00` | `00-FF` | `02` | `00/ 01` | `00-08` | `01-09` |

##### Response

| Header | Packet size | Pad | Seq | ?? | Success |
| :---- | :---- | :---- | :---- | :---- | :---- |
| `26` | `06` | `00` | `00-FF` | `02` | `C9/CA` |

#### Voice Activation on Head Lift Settings

Enables or Disables streaming audio to the phone when the head is lifted. A packet size of 06 indicates the packet contains this setting instead of the height and depth settings.

TODO

### Set Wear Detection Settings (0x27)

Enable or disable Wear Detection. When enabled, additional 0xF5 messages are sent when worn or not. [Response is generic](#generic-command-response).

| Command | Enable/Disable |
| :---- | :---- |
| `27` | `00~01` |

### Set Notification Auto Display Settings (0x4F)

Enables or disables the notification auto displaying on the glasses and the amount of time that the notification will be shown. Send to both sides. [Response is generic](#generic-command-response).

| Command | Enable/Disable | Display Timeout (seconds) |
| :---- | :---- | :---- |
| `4F` | `00~01` | `00~FF` |

### Set Calendar Event(0x58)

TODO

# System Commands

### Set Debug Mode (0x23 0x6C)

Enables debug logging on the glasses. [Response is generic](#generic-command-response). Oddly enough, `00` is enable while `C1` is disable. Log lines will have a packet header of `0xF4`.

| Command | Enable/Disable |
| :---- | :---- |
| `23 6C` | `00 / C1` |

### Send Reboot (0x23 0x72)

Reboots the glasses. No response.

| Command | Subcommand |
| :---- | :---- |
| `23` | `72` |

### Get Firmware Information(0x23 74\)

Send and the device should respond with fw build information

| Command | Subcommand |
| :---- | :---- |
| `23` | `74` |

#### Response

This response kind of sucks because it has no header and is just raw ASCII data. Currently it always starts with “net”.

| ASCII Payload |
| :---- |
| `net build time: 2024-12-28 20:21:57, app build time 2024-12-28 20:20:45, ver 1.4.5, JBD DeviceID 4010` |

# Messages

These are messages the glasses will send to the app unprompted when an event happens or they want to put the status in.

## General Status (0x22)

Sent periodically from the glasses and contain information about the state of the glasses including Low battery, what the current screen is and a few other things.

TODO 

## Device Events (0xF5)

| Header | Sub | Payload | Description |
| :---- | :---- | :---- | :---- |
| `F5` | `00` | `??` | `TouchPad Double Tap` |
| `F5` | `01` |  | `TouchPad Single Tap` |
| `F5` | `02` |  | `Head Up` |
| `F5` | `03` |  | `Head Down` |
| `F5` | `04` |  | `TouchPad Triple Tap` |
| `F5` | `05` |  | `TouchPad Triple Tap` |
| `F5` | `06` | `N/A` | `Glasses are worn` |
| `F5` | `07` |  | `Glasses taken off, not in box` |
| `F5` | `08` | `N/A` | `Put in case, lid open` |
| `F5` | `09` | `00 / 01` | `charging?` |
| `F5` | `0A` |  | `Put in case, lid closed, case not plugged in` |
| `F5` | `0B` |  | `Put in case, lid closed, case plugged in` |
| `F5` | `0C` |  |  |
| `F5` | `0D` |  |  |
| `F5` | `0E` | `00 / 01` | `Case Charging` |
| `F5` | `0F` | `00~64 (00 x 21)` | `Case Battery percent` |
| `F5` | `10` |  |  |
| `F5` | `11` |  | `BLE Paired Success?` |
| `F5` | `12` |  | `Right TouchPad pressed,held and released` |
| `F5` | `17` |  | `Left TouchPad pressed and held` |
| `F5` | `18` |  | `Left TouchPad pressed Released` |
| `F5` |  |  |  |
| `F5` |  |  |  |
| `F5` |  |  |  |
| `F5` | `1e` |  | `Open Dashboard (double tap)` |
| `F5` | `1f` |  | `Close Dashboard (double tap)` |
| `F5` | `20` |  | `Double tap either side when set to translate or transcribe` |
