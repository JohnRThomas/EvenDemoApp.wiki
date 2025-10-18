# Even Realities G1 BLE Protocol
G1’s dual Bluetooth communication is unique, each arm corresponds to a separate BLE connection. During communication, unless the protocol specifies sending data to only one side, the app should:
    First send data to the left side.
    Then send data to the right side after receiving a successful acknowledgment from the left.

# Generic Command Response
Many commands will simply respond with a generic success/failure message. The header will repeat the command id back, and one additional byte which will be either success or failure. This is recorded here and referenced by all commands that operate this way to avoid duplicating the same response for all such messages.

## Response
Command | Subcommand | Description
-- | -- | --
XX | C9 | Success
XX | CA | Failure
XX | CB | Continue data





# Commands
Commands are messages the App can send to the glasses. The glasses may optionally respond.

## Microphone Control (0x0E)
	enable:
    	0: Disable the MIC (turn off sound pickup).
    	1: Enable the MIC (turn on sound pickup).

### Response

	Command: 0x0E
	rsp_status (Response Status):
    	0xC9: Success
    	0xCA: Failure
	enable:
    	0: MIC disabled.
    	1: MIC enabled.

## Send Quick Note (0x1E)
TODO
sent status 1e  L 0 , sent size: 16  sent: 1e 10 00 29 03 01 00 01 00 03 00 01 00 01 00 00
received L len: 10,--1e 10 00 29 03 01 00 01 00 00

## Send Bitmap (0x15)
TODO

## Send Heartbeat (0x25)Needs to be sent periodically to keep the device connected. Disconnection happens after 32 seconds, so send it every 28-30 seconds. The heartbeat sequence is unique to heartbeats and is different from the global sequence number.
Command | HB Sequence
-- | --
25 | 00~FF

## Send Unpair (0x47)
TODO


# System Commands
## Send Reboot (0x23 0x72)
Reboots the glasses. No response.
Command | Subcommand
-- | --
23 | 72

