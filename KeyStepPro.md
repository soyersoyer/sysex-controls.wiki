# KeyStep Pro

## amidi -l

```
Dir Device    Name
IO  hw:3,0,0  KeyStep Pro MIDI 1

```


## lsusb -v -d 1c75:
<details>
<summary>lsusb -v -d 1c75:</summary>
```
Bus 003 Device 014: ID 1c75:0218 Arturia KeyStep Pro
Couldn't open device, some information will be missing
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.01
  bDeviceClass            0 [unknown]
  bDeviceSubClass         0 [unknown]
  bDeviceProtocol         0 
  bMaxPacketSize0        64
  idVendor           0x1c75 Arturia
  idProduct          0x0218 KeyStep Pro
  bcdDevice            2.00
  iManufacturer           1 Arturia
  iProduct                2 KeyStep Pro
  iSerial                 3 000000000001
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength       0x0077
    bNumInterfaces          3
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xc0
      Self Powered
    MaxPower              500mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           0
      bInterfaceClass       254 Application Specific Interface
      bInterfaceSubClass      1 Device Firmware Update
      bInterfaceProtocol      2 
      iInterface              6 
      Device Firmware Upgrade Interface Descriptor:
        bLength                             9
        bDescriptorType                    33
        bmAttributes                       11
          Will Detach
          Manifestation Intolerant
          Upload Supported
          Download Supported
        wDetachTimeout                    255 milliseconds
        wTransferSize                      64 bytes
        bcdDFUVersion                   1.10
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       0
      bNumEndpoints           0
      bInterfaceClass         1 Audio
      bInterfaceSubClass      1 Control Device
      bInterfaceProtocol      0 
      iInterface              0 
      AudioControl Interface Descriptor:
        bLength                 9
        bDescriptorType        36
        bDescriptorSubtype      1 (HEADER)
        bcdADC               1.00
        wTotalLength       0x0009
        bInCollection           1
        baInterfaceNr(0)        2
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        2
      bAlternateSetting       0
      bNumEndpoints           2
      bInterfaceClass         1 Audio
      bInterfaceSubClass      3 MIDI Streaming
      bInterfaceProtocol      0 
      iInterface              0 
      MIDIStreaming Interface Descriptor:
        bLength                 7
        bDescriptorType        36
        bDescriptorSubtype      1 (HEADER)
        bcdADC               1.00
        wTotalLength       0x0041
      MIDIStreaming Interface Descriptor:
        bLength                 6
        bDescriptorType        36
        bDescriptorSubtype      2 (MIDI_IN_JACK)
        bJackType               1 Embedded
        bJackID                 1
        iJack                   0 
      MIDIStreaming Interface Descriptor:
        bLength                 6
        bDescriptorType        36
        bDescriptorSubtype      2 (MIDI_IN_JACK)
        bJackType               2 External
        bJackID                 2
        iJack                   0 
      MIDIStreaming Interface Descriptor:
        bLength                 9
        bDescriptorType        36
        bDescriptorSubtype      3 (MIDI_OUT_JACK)
        bJackType               1 Embedded
        bJackID                 3
        bNrInputPins            1
        baSourceID( 0)          2
        BaSourcePin( 0)         1
        iJack                   0 
      MIDIStreaming Interface Descriptor:
        bLength                 9
        bDescriptorType        36
        bDescriptorSubtype      3 (MIDI_OUT_JACK)
        bJackType               2 External
        bJackID                 4
        bNrInputPins            1
        baSourceID( 0)          1
        BaSourcePin( 0)         1
        iJack                   0 
      Endpoint Descriptor:
        bLength                 9
        bDescriptorType         5
        bEndpointAddress     0x01  EP 1 OUT
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               0
        bRefresh                0
        bSynchAddress           0
        MIDIStreaming Endpoint Descriptor:
          bLength                 5
          bDescriptorType        37
          bDescriptorSubtype      1 (Invalid)
          bNumEmbMIDIJack         1
          baAssocJackID( 0)       1
      Endpoint Descriptor:
        bLength                 9
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               0
        bRefresh                0
        bSynchAddress           0
        MIDIStreaming Endpoint Descriptor:
          bLength                 5
          bDescriptorType        37
          bDescriptorSubtype      1 (Invalid)
          bNumEmbMIDIJack         1
          baAssocJackID( 0)       3

```
</details>
## MCC, open controller, SysEX log: 
<details>
<summary>MCC, open controller, SysEX log </summary>

```
Out:  F0  7E  7F  06  01  F7  |  Sysex
 In:  F0  7E  7F  06  02  00  20  6B  02  00  09  00  25  14  05  02  F7  |  Sysex
Out:  F0  7E  7F  06  01  F7  |  Sysex
 In:  F0  7E  7F  06  02  00  20  6B  02  00  09  00  25  14  05  02  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  46  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  46  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  4B  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  4B  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  47  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  47  01  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  4C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  4C  01  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  48  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  48  02  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  4D  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  4D  02  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  49  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  49  03  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  4E  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  4E  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  4A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  4A  09  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  4F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  4F  09  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  7A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  7A  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  7B  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  7B  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  0B  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  0B  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  7C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  7C  01  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  72  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  72  01  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  74  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  74  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  73  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  73  03  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  03  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  03  01  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  02  01  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  04  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  04  01  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  3B  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  3B  02  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  3C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  3D  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  3D  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  3E  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  3E  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  3F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  3F  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  40  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  40  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  41  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  41  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  08  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  08  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  06  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  06  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  0A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  0A  24  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  0E  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  0E  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  12  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  12  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  16  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  16  04  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  0A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  0A  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  07  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  07  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  0B  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  0B  24  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  0F  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  13  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  13  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  17  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  17  04  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  0B  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  0B  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  08  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  08  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  0C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  0C  24  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  10  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  14  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  14  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  18  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  18  04  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  0C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  0C  7F  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  09  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  09  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  0D  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  0D  24  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  11  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  11  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  15  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  15  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  19  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  19  04  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  0D  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  0D  7F  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  00  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  01  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  02  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  03  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  03  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  0B  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  0B  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  0B  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  0B  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  04  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  04  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  05  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  05  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  06  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  06  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  07  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  07  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  50  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  50  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  0B  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  0B  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  0B  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  0B  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  0B  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  0B  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  0B  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  0B  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  1C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  1C  4A  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  21  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  21  03  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  26  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  26  7F  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  30  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  30  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  35  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  35  7F  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  1D  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  1D  4B  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  22  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  22  03  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  27  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  27  7F  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  31  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  31  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  36  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  36  7F  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  1E  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  1E  4C  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  23  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  23  03  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  28  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  28  7F  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  32  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  32  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  37  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  37  7F  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  1F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  1F  4D  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  24  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  24  03  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  29  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  29  7F  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  33  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  33  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  38  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  38  7F  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  20  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  20  4E  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  25  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  25  03  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  2A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  2A  7F  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  34  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  34  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  39  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  39  7F  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  43  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  43  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  44  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  44  09  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  6B  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  6B  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  51  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  51  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  52  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  52  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  53  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  53  24  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  54  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  54  25  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  55  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  55  26  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  56  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  56  27  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  57  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  57  28  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  58  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  58  29  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  0B  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  0B  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  59  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  59  2A  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  5A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  5A  2B  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  5B  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  5B  2C  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  5C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  5C  2D  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  5D  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  5D  2E  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  5E  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  5E  2F  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  0B  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  0B  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  5F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  5F  30  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  60  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  60  31  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  61  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  61  32  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  62  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  62  33  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  63  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  63  34  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  64  35  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  31  00  41  0B  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  32  00  41  0B  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  65  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  65  36  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  66  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  66  37  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  67  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  67  38  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  68  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  68  39  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  69  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  69  3A  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  6A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  6A  3B  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  6C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  6C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  6D  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  6D  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  00  41  6E  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  00  41  6E  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex

```
</details>
## Project 1 recall
<details>
<summary>Project 1 recall</summary>
```
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  0E  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  0E  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  0E  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  0E  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  0E  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  0E  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  0E  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  0E  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  0E  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  0E  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  0E  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  0E  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  0E  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  0E  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  0E  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  0E  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  0E  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  0E  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  0E  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  0E  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  0E  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  0E  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  0E  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  0E  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  0E  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  0E  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  0E  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  0E  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  0E  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  0E  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  0E  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  0E  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  0E  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  28  01  7C  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  28  01  7C  0F  01  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  61  01  7C  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  61  01  7C  0F  01  19  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  62  01  7C  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  62  01  7C  0F  01  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  63  01  7C  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  63  01  7C  0F  01  14  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  64  01  7C  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  64  01  7C  0F  01  1A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6B  01  7C  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6B  01  7C  0F  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6C  01  7C  0F  01  F7  |  Sysex
 In:  90  4A  52  |  Ch 1 Note On  D4
 In:  F0  00  20  6B  7F  42  0C  01  6C  01  7C  0F  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  01  7C  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  01  7C  0F  01  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  01  7C  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  01  7C  0F  01  07  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  01  7C  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  01  7C  0F  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  01  7C  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  01  7C  0F  01  31  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  01  7C  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  01  7C  0F  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  14  01  7C  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  14  01  7C  0F  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  15  01  7C  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  15  01  7C  0F  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  16  01  7C  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  16  01  7C  0F  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  17  01  7C  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  17  01  7C  0F  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7C  0F  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7C  0F  01  01  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7C  0F  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7C  0F  01  01  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7C  0F  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7C  0F  01  11  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7C  0F  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7C  0F  01  11  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7C  0F  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7C  0F  01  21  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7C  0F  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7C  0F  01  21  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7C  0F  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7C  0F  01  31  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7C  0F  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7C  0F  01  31  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  0F  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  0F  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  0F  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  0F  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  0F  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  0F  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  0F  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  0F  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  0F  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  0F  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  0F  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  0F  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  0F  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  0F  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  0F  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  0F  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  0F  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  0F  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  0F  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  0F  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  0F  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  0F  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  0F  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  0F  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  0F  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  0F  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  0F  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  0F  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  0F  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  0F  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  0F  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  0F  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  0F  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  0F  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  0F  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  0F  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  0F  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  0F  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  0F  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  0F  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  0F  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  0F  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  0F  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  0F  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  0F  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  0F  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  0F  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  0F  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  0F  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  0F  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  0F  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  0F  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  0F  03  11  10  F7  |  Sysex
 In:  80  4A  00  |  Ch 1 Note Off D4
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  0F  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  0F  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  0F  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  0F  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  0F  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  0F  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  0F  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  0F  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  0F  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  0F  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  0F  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  0F  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  0F  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  0F  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  0F  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  0F  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  0F  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  0F  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  0F  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  0F  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  0F  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  0F  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  0F  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  0F  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  0F  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  0F  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  0F  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  0F  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  0F  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  0F  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  0F  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  0F  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  0F  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  0F  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  0F  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  0F  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  0F  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  0F  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  0F  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  0F  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  0F  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  0F  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  0F  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  0F  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  0F  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  0F  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  0F  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  0F  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  0F  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  0F  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  0F  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  0F  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  0F  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  0F  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  0F  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  0F  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  0F  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  0F  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  0F  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  0F  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  0F  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  0F  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  0F  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  0F  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  0F  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  0F  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  0F  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  0F  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  0F  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  0F  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  0F  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  0F  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  0F  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  0F  01  31  10  F7  |  Sysex
 In:  90  4D  54  |  Ch 1 Note On  F4
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  0F  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  0F  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  0F  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  0F  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  0F  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  0F  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  0F  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  0F  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  0F  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  0F  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  0F  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  0F  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  0F  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  0F  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  0F  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  0F  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  0F  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  28  01  7C  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  28  01  7C  10  01  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  61  01  7C  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  61  01  7C  10  01  19  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  62  01  7C  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  62  01  7C  10  01  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  63  01  7C  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  63  01  7C  10  01  14  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  64  01  7C  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  64  01  7C  10  01  1A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6B  01  7C  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6B  01  7C  10  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6C  01  7C  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6C  01  7C  10  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  01  7C  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  01  7C  10  01  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  01  7C  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  01  7C  10  01  07  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  01  7C  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  01  7C  10  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  01  7C  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  01  7C  10  01  31  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  01  7C  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  01  7C  10  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  14  01  7C  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  14  01  7C  10  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  15  01  7C  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  15  01  7C  10  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  16  01  7C  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  16  01  7C  10  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  17  01  7C  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  17  01  7C  10  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7C  10  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7C  10  01  01  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7C  10  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7C  10  01  01  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7C  10  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7C  10  01  11  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7C  10  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7C  10  01  11  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7C  10  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7C  10  01  21  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7C  10  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7C  10  01  21  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7C  10  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7C  10  01  31  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7C  10  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7C  10  01  31  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  10  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  10  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  10  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  10  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  10  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  10  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  10  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  10  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  10  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  10  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  10  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  10  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  10  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  10  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  10  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  10  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  10  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  10  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  10  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  10  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  10  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  10  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  10  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  10  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  10  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  10  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  10  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  10  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  10  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  10  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  10  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  10  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  10  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  10  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  10  03  01  10  F7  |  Sysex
 In:  80  4D  00  |  Ch 1 Note Off F4
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  10  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  10  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  10  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  10  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  10  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  10  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  10  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  10  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  10  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  10  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  10  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  10  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  10  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  10  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  10  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  10  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  10  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  10  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  10  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  10  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  10  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  10  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  10  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  10  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  10  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  10  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  10  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  10  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  10  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  10  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  10  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  10  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  10  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  10  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  10  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  10  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  10  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  10  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  10  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  10  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  10  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  10  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  10  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  10  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  10  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  10  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  10  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  10  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  10  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  10  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  10  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  10  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  10  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  10  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  10  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  10  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  10  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  10  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  10  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  10  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  10  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  10  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  10  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  10  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  10  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  10  03  21  10  F7  |  Sysex
 In:  90  51  43  |  Ch 1 Note On  A4
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  10  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  10  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  10  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  10  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  10  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  10  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  10  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  10  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  10  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  10  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  10  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7C  10  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7C  10  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  10  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  10  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  10  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  10  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7C  10  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7C  10  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  10  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  10  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  10  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  10  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7C  10  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7C  10  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  10  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  10  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  10  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  10  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7C  10  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7C  10  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  10  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  10  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  10  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  10  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7C  10  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7C  10  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  10  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  10  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  10  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  10  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7C  10  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7C  10  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  01  27  7D  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  01  27  7D  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  01  55  7D  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  01  55  7D  20  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  01  56  7D  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  01  56  7D  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  01  7A  7D  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  01  7A  7D  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  01  3B  7D  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  01  3B  7D  0A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7D  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7D  01  01  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7D  02  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7D  02  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7D  03  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7D  03  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7D  04  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7D  04  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7D  05  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7D  05  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7D  06  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7D  06  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7D  07  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7D  07  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7D  08  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7D  08  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7D  09  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7D  09  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7D  0A  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7D  0A  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7D  0B  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7D  0B  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7D  0C  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7D  0C  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7D  0D  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7D  0D  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7D  0E  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7D  0E  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7D  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7D  0F  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7D  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7D  10  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  28  01  7D  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  28  01  7D  01  01  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  61  01  7D  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  61  01  7D  01  01  19  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  62  01  7D  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  62  01  7D  01  01  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  63  01  7D  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  63  01  7D  01  01  14  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  64  01  7D  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  64  01  7D  01  01  1A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6B  01  7D  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6B  01  7D  01  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6C  01  7D  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6C  01  7D  01  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  01  7D  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  01  7D  01  01  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  01  7D  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  01  7D  01  01  07  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  01  7D  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  01  7D  01  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  01  7D  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  01  7D  01  01  31  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  01  7D  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  01  7D  01  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  14  01  7D  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  14  01  7D  01  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  15  01  7D  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  15  01  7D  01  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  16  01  7D  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  16  01  7D  01  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  17  01  7D  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  17  01  7D  01  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  01  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  01  01  01  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  01  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  01  01  01  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  01  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  01  01  11  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  01  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  01  01  11  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  01  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  01  01  21  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  01  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  01  01  21  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  01  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  01  01  31  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  01  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  01  01  31  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  01  01  01  10  F7  |  Sysex
 In:  80  51  00  |  Ch 1 Note Off A4
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  01  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  01  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  01  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  01  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  01  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  01  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  01  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  01  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  01  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  01  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  01  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  01  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  01  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  01  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  01  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  01  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  01  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  01  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  01  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  90  4D  5D  |  Ch 1 Note On  F4
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  01  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  01  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  01  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  01  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  01  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  01  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  01  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  01  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  01  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  01  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  01  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  01  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  01  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  01  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  01  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  01  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  01  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  01  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  01  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  01  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  01  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  01  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  01  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  01  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  01  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  01  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  01  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  01  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  01  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  01  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  01  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  01  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  01  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  01  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  01  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  01  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  01  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  01  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  01  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  01  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  01  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  01  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  01  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  01  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  01  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  01  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  01  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  01  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  01  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  01  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  01  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  01  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  01  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  01  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  01  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  01  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  01  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  01  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  01  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  01  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  01  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  01  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  01  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  01  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  01  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  01  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  01  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  01  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  01  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  01  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  01  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  01  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  01  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  01  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  01  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  01  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  01  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  01  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  01  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  01  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  01  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  01  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  01  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  01  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  01  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  01  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  01  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  01  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  01  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  01  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  01  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  01  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  01  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  01  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  01  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  01  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  01  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  01  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  01  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  01  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  01  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  01  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  01  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  01  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  01  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  01  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  01  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  01  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  01  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  01  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  01  03  31  10  F7  |  Sysex
 In:  80  4D  00  |  Ch 1 Note Off F4
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  01  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  01  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  01  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  01  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  01  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  01  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  01  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  01  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  01  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  01  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  01  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  01  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  01  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  28  01  7D  02  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  28  01  7D  02  01  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  61  01  7D  02  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  61  01  7D  02  01  19  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  62  01  7D  02  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  62  01  7D  02  01  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  63  01  7D  02  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  63  01  7D  02  01  14  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  64  01  7D  02  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  64  01  7D  02  01  1A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6B  01  7D  02  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6B  01  7D  02  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6C  01  7D  02  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6C  01  7D  02  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  01  7D  02  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  01  7D  02  01  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  01  7D  02  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  01  7D  02  01  07  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  01  7D  02  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  01  7D  02  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  01  7D  02  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  01  7D  02  01  31  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  01  7D  02  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  01  7D  02  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  14  01  7D  02  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  14  01  7D  02  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  15  01  7D  02  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  15  01  7D  02  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  16  01  7D  02  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  16  01  7D  02  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  17  01  7D  02  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  17  01  7D  02  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  02  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  02  01  01  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  02  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  02  01  01  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  02  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  02  01  11  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  02  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  02  01  11  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  02  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  02  01  21  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  02  01  21  10  F7  |  Sysex
 In:  90  4A  57  |  Ch 1 Note On  D4
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  02  01  21  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  02  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  02  01  31  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  02  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  02  01  31  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  02  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  02  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  02  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  02  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  02  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  02  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  02  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  02  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  02  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  02  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  02  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  02  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  02  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  02  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  02  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  02  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  02  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  02  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  02  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  02  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  02  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  02  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  02  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  02  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  02  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  02  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  02  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  02  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  02  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  02  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  02  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  02  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  02  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  02  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  02  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  02  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  02  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  02  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  02  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  02  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  02  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  02  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  02  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  02  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  02  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  02  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  02  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  02  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  02  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  02  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  02  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  02  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  02  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  02  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  02  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  02  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  02  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  02  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  02  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  02  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  02  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  02  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  02  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  02  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  02  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  02  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  02  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  02  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  02  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  02  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  02  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  02  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  02  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  02  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  02  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  02  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  02  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  02  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  02  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  02  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  02  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  02  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  02  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  02  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  02  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  02  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  02  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  02  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  02  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  02  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  02  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  02  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  02  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  02  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  80  4A  00  |  Ch 1 Note Off D4
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  02  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  02  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  02  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  02  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  02  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  02  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  02  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  02  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  02  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  02  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  02  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  02  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  02  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  02  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  02  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  02  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  02  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  02  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  02  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  02  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  02  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  02  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  02  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  02  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  02  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  02  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  02  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  02  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  02  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  02  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  02  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  02  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  02  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  02  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  02  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  02  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  02  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  02  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  02  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  02  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  02  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  02  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  02  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  02  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  02  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  02  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  02  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  02  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  02  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  02  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  28  01  7D  03  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  28  01  7D  03  01  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  61  01  7D  03  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  61  01  7D  03  01  19  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  62  01  7D  03  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  62  01  7D  03  01  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  63  01  7D  03  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  63  01  7D  03  01  14  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  64  01  7D  03  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  64  01  7D  03  01  1A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6B  01  7D  03  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6B  01  7D  03  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6C  01  7D  03  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6C  01  7D  03  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  01  7D  03  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  01  7D  03  01  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  01  7D  03  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  01  7D  03  01  07  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  01  7D  03  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  01  7D  03  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  01  7D  03  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  01  7D  03  01  31  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  01  7D  03  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  01  7D  03  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  14  01  7D  03  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  14  01  7D  03  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  15  01  7D  03  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  15  01  7D  03  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  16  01  7D  03  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  16  01  7D  03  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  17  01  7D  03  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  17  01  7D  03  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  03  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  03  01  01  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  03  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  03  01  01  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  03  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  03  01  11  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  03  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  03  01  11  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  03  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  03  01  21  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  03  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  03  01  21  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  03  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  03  01  31  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  03  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  03  01  31  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  03  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  03  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  03  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  03  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  03  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  03  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  03  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  03  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  03  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  03  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  03  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  03  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  03  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  03  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  03  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  03  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  03  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  03  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  03  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  03  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  03  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  03  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  03  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  03  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  03  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  03  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  03  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  03  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  03  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  03  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  03  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  03  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  03  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  03  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  03  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  03  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  03  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  03  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  03  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  03  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  03  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  03  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  03  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  03  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  03  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  03  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  03  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  03  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  03  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  03  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  03  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  03  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  03  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  03  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  03  01  11  10  F7  |  Sysex
 In:  90  4D  57  |  Ch 1 Note On  F4
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  03  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  03  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  03  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  03  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  03  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  03  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  03  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  03  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  03  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  03  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  03  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  03  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  03  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  03  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  03  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  03  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  03  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  03  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  03  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  03  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  03  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  03  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  03  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  03  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  03  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  03  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  03  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  03  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  03  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  03  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  03  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  03  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  03  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  03  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  03  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  03  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  03  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  03  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  03  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  03  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  03  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  03  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  03  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  03  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  03  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  03  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  03  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  03  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  03  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  03  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  03  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  03  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  03  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  03  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  03  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  03  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  03  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  03  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  03  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  03  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  03  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  03  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  03  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  03  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  03  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  03  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  03  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  03  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  03  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  03  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  03  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  03  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  03  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  03  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  03  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  03  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  03  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  03  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  03  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  03  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  03  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  03  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  03  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  03  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  03  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  03  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  03  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  03  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  03  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  28  01  7D  04  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  28  01  7D  04  01  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  61  01  7D  04  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  61  01  7D  04  01  19  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  62  01  7D  04  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  62  01  7D  04  01  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  63  01  7D  04  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  63  01  7D  04  01  14  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  64  01  7D  04  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  64  01  7D  04  01  1A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6B  01  7D  04  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6B  01  7D  04  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6C  01  7D  04  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6C  01  7D  04  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  01  7D  04  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  01  7D  04  01  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  01  7D  04  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  01  7D  04  01  07  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  01  7D  04  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  01  7D  04  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  01  7D  04  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  01  7D  04  01  31  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  01  7D  04  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  01  7D  04  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  14  01  7D  04  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  14  01  7D  04  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  15  01  7D  04  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  15  01  7D  04  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  16  01  7D  04  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  16  01  7D  04  01  00  F7  |  Sysex
 In:  80  4D  00  |  Ch 1 Note Off F4
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  17  01  7D  04  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  17  01  7D  04  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  04  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  04  01  01  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  04  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  04  01  01  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  04  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  04  01  11  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  04  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  04  01  11  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  04  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  04  01  21  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  04  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  04  01  21  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  04  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  04  01  31  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  04  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  04  01  31  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  04  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  04  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  04  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  04  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  04  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  04  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  04  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  04  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  04  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  04  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  04  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  04  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  04  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  04  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  04  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  04  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  04  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  04  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  04  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  04  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  04  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  04  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  04  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  04  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  04  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  04  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  04  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  04  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  04  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  04  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  04  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  04  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  04  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  04  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  04  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  04  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  04  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  04  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  04  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  04  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  04  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  04  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  04  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  04  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  04  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  04  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  04  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  04  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  04  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  04  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  04  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  04  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  04  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  04  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  04  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  04  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  04  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  04  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  04  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  04  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  04  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  04  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  04  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  04  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  04  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  04  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  04  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  04  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  04  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  04  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  04  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  04  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  04  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  04  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  04  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  04  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  04  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  04  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  04  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  04  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  04  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  04  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  04  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  04  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  04  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  04  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  04  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  04  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  04  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  04  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  04  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  04  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  04  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  04  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  04  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  04  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  04  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  04  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  04  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  04  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  04  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  04  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  04  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  04  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  04  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  04  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  04  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  04  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  04  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  04  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  04  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  04  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  04  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  04  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  04  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  04  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  04  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  04  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  04  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  04  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  04  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  04  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  04  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  04  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  04  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  04  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  04  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  04  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  04  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  04  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  04  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  04  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  04  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  04  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  04  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  04  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  04  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  04  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  04  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  04  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  04  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  04  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  04  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  04  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  28  01  7D  05  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  28  01  7D  05  01  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  61  01  7D  05  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  61  01  7D  05  01  19  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  62  01  7D  05  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  62  01  7D  05  01  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  63  01  7D  05  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  63  01  7D  05  01  14  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  64  01  7D  05  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  64  01  7D  05  01  1A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6B  01  7D  05  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6B  01  7D  05  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6C  01  7D  05  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6C  01  7D  05  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  01  7D  05  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  01  7D  05  01  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  01  7D  05  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  01  7D  05  01  07  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  01  7D  05  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  01  7D  05  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  01  7D  05  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  01  7D  05  01  31  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  01  7D  05  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  01  7D  05  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  14  01  7D  05  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  14  01  7D  05  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  15  01  7D  05  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  15  01  7D  05  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  16  01  7D  05  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  16  01  7D  05  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  17  01  7D  05  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  17  01  7D  05  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  05  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  05  01  01  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  05  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  05  01  01  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  05  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  05  01  11  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  05  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  05  01  11  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  05  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  05  01  21  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  05  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  05  01  21  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  05  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  05  01  31  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  05  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  05  01  31  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  05  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  05  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  05  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  05  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  05  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  05  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  05  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  05  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  05  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  05  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  05  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  05  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  05  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  05  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  05  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  05  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  05  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  05  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  05  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  05  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  05  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  05  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  05  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  05  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  05  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  05  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  05  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  05  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  05  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  05  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  05  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  05  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  05  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  05  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  05  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  05  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  05  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  05  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  05  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  05  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  05  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  05  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  05  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  05  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  05  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  05  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  05  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  05  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  05  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  05  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  05  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  05  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  05  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  05  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  05  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  05  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  05  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  05  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  05  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  05  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  05  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  05  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  05  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  05  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  05  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  05  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  05  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  05  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  05  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  05  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  05  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  05  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  05  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  05  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  05  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  05  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  05  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  05  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  05  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  05  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  05  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  05  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  05  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  05  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  05  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  05  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  05  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  05  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  05  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  05  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  05  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  05  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  05  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  05  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  05  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  05  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  05  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  05  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  05  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  05  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  05  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  05  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  05  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  05  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  05  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  05  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  05  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  05  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  05  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  05  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  05  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  05  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  05  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  05  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  05  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  05  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  05  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  05  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  05  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  05  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  05  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  05  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  05  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  05  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  05  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  05  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  05  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  05  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  05  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  05  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  05  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  05  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  05  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  05  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  05  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  05  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  05  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  05  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  05  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  05  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  05  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  05  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  05  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  05  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  28  01  7D  06  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  28  01  7D  06  01  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  61  01  7D  06  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  61  01  7D  06  01  19  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  62  01  7D  06  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  62  01  7D  06  01  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  63  01  7D  06  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  63  01  7D  06  01  14  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  64  01  7D  06  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  64  01  7D  06  01  1A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6B  01  7D  06  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6B  01  7D  06  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6C  01  7D  06  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6C  01  7D  06  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  01  7D  06  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  01  7D  06  01  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  01  7D  06  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  01  7D  06  01  07  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  01  7D  06  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  01  7D  06  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  01  7D  06  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  01  7D  06  01  31  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  01  7D  06  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  01  7D  06  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  14  01  7D  06  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  14  01  7D  06  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  15  01  7D  06  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  15  01  7D  06  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  16  01  7D  06  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  16  01  7D  06  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  17  01  7D  06  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  17  01  7D  06  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  06  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  06  01  01  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  06  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  06  01  01  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  06  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  06  01  11  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  06  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  06  01  11  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  06  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  06  01  21  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  06  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  06  01  21  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  06  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  06  01  31  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  06  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  06  01  31  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  06  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  06  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  06  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  06  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  06  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  06  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  06  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  06  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  06  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  06  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  06  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  06  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  06  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  06  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  06  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  06  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  06  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  06  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  06  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  06  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  06  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  06  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  06  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  06  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  06  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  06  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  06  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  06  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  06  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  06  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  06  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  06  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  06  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  06  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  06  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  06  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  06  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  06  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  06  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  06  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  06  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  06  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  06  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  06  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  06  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  06  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  06  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  06  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  06  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  06  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  06  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  06  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  06  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  06  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  06  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  06  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  06  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  06  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  06  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  06  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  06  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  06  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  06  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  06  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  06  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  06  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  06  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  06  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  06  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  06  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  06  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  06  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  06  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  06  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  06  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  06  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  06  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  06  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  06  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  06  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  06  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  06  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  06  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  06  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  06  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  06  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  06  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  06  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  06  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  06  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  06  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  06  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  06  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  06  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  06  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  06  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  06  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  06  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  06  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  06  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  06  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  06  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  06  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  06  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  06  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  06  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  06  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  06  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  06  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  06  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  06  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  06  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  06  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  06  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  06  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  06  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  06  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  06  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  06  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  06  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  06  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  06  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  06  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  06  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  06  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  06  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  06  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  06  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  06  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  06  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  06  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  06  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  06  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  06  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  06  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  06  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  06  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  06  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  06  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  06  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  06  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  06  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  06  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  06  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  28  01  7D  07  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  28  01  7D  07  01  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  61  01  7D  07  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  61  01  7D  07  01  19  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  62  01  7D  07  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  62  01  7D  07  01  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  63  01  7D  07  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  63  01  7D  07  01  14  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  64  01  7D  07  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  64  01  7D  07  01  1A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6B  01  7D  07  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6B  01  7D  07  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6C  01  7D  07  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6C  01  7D  07  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  01  7D  07  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  01  7D  07  01  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  01  7D  07  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  01  7D  07  01  07  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  01  7D  07  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  01  7D  07  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  01  7D  07  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  01  7D  07  01  31  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  01  7D  07  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  01  7D  07  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  14  01  7D  07  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  14  01  7D  07  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  15  01  7D  07  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  15  01  7D  07  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  16  01  7D  07  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  16  01  7D  07  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  17  01  7D  07  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  17  01  7D  07  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  07  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  07  01  01  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  07  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  07  01  01  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  07  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  07  01  11  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  07  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  07  01  11  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  07  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  07  01  21  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  07  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  07  01  21  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  07  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  07  01  31  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  07  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  07  01  31  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  07  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  07  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  07  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  07  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  07  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  07  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  07  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  07  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  07  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  07  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  07  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  07  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  07  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  07  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  07  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  07  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  07  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  07  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  07  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  07  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  07  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  07  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  07  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  07  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  07  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  07  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  07  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  07  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  07  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  07  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  07  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  07  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  07  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  07  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  07  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  07  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  07  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  07  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  07  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  07  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  07  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  07  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  07  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  07  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  07  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  07  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  07  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  07  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  07  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  07  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  07  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  07  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  07  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  07  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  07  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  07  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  07  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  07  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  07  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  07  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  07  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  07  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  07  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  07  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  07  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  07  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  07  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  07  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  07  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  07  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  07  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  07  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  07  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  07  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  07  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  07  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  07  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  07  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  07  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  07  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  07  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  07  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  07  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  07  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  07  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  07  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  07  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  07  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  07  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  07  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  07  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  07  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  07  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  07  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  07  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  07  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  07  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  07  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  07  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  07  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  07  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  07  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  07  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  07  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  07  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  07  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  07  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  07  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  07  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  07  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  07  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  07  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  07  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  07  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  07  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  07  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  07  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  07  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  07  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  07  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  07  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  07  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  07  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  07  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  07  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  07  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  07  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  07  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  07  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  07  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  07  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  07  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  07  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  07  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  07  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  07  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  07  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  07  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  07  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  07  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  07  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  07  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  07  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  07  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  28  01  7D  08  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  28  01  7D  08  01  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  61  01  7D  08  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  61  01  7D  08  01  19  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  62  01  7D  08  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  62  01  7D  08  01  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  63  01  7D  08  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  63  01  7D  08  01  14  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  64  01  7D  08  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  64  01  7D  08  01  1A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6B  01  7D  08  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6B  01  7D  08  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6C  01  7D  08  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6C  01  7D  08  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  01  7D  08  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  01  7D  08  01  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  01  7D  08  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  01  7D  08  01  07  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  01  7D  08  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  01  7D  08  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  01  7D  08  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  01  7D  08  01  31  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  01  7D  08  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  01  7D  08  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  14  01  7D  08  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  14  01  7D  08  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  15  01  7D  08  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  15  01  7D  08  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  16  01  7D  08  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  16  01  7D  08  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  17  01  7D  08  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  17  01  7D  08  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  08  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  08  01  01  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  08  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  08  01  01  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  08  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  08  01  11  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  08  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  08  01  11  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  08  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  08  01  21  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  08  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  08  01  21  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  08  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  08  01  31  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  08  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  08  01  31  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  08  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  08  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  08  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  08  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  08  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  08  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  08  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  08  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  08  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  08  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  08  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  08  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  08  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  08  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  08  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  08  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  08  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  08  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  08  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  08  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  08  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  08  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  08  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  08  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  08  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  08  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  08  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  08  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  08  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  08  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  08  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  08  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  08  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  08  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  08  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  08  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  08  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  08  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  08  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  08  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  08  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  08  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  08  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  08  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  08  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  08  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  08  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  08  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  08  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  08  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  08  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  08  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  08  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  08  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  08  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  08  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  08  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  08  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  08  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  08  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  08  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  08  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  08  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  08  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  08  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  08  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  08  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  08  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  08  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  08  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  08  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  08  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  08  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  08  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  08  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  08  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  08  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  08  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  08  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  08  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  08  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  08  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  08  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  08  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  08  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  08  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  08  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  08  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  08  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  08  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  08  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  08  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  08  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  08  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  08  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  08  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  08  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  08  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  08  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  08  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  08  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  08  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  08  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  08  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  08  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  08  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  08  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  08  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  08  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  08  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  08  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  08  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  08  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  08  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  08  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  08  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  08  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  08  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  08  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  08  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  08  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  08  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  08  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  08  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  08  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  08  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  08  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  08  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  08  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  08  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  08  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  08  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  08  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  08  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  08  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  08  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  08  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  08  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  08  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  08  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  08  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  08  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  08  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  08  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  28  01  7D  09  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  28  01  7D  09  01  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  61  01  7D  09  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  61  01  7D  09  01  19  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  62  01  7D  09  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  62  01  7D  09  01  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  63  01  7D  09  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  63  01  7D  09  01  14  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  64  01  7D  09  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  64  01  7D  09  01  1A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6B  01  7D  09  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6B  01  7D  09  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6C  01  7D  09  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6C  01  7D  09  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  01  7D  09  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  01  7D  09  01  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  01  7D  09  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  01  7D  09  01  07  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  01  7D  09  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  01  7D  09  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  01  7D  09  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  01  7D  09  01  31  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  01  7D  09  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  01  7D  09  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  14  01  7D  09  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  14  01  7D  09  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  15  01  7D  09  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  15  01  7D  09  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  16  01  7D  09  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  16  01  7D  09  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  17  01  7D  09  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  17  01  7D  09  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  09  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  09  01  01  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  09  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  09  01  01  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  09  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  09  01  11  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  09  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  09  01  11  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  09  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  09  01  21  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  09  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  09  01  21  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  09  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  09  01  31  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  09  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  09  01  31  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  09  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  09  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  09  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  09  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  09  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  09  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  09  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  09  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  09  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  09  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  09  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  09  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  09  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  09  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  09  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  09  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  09  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  09  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  09  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  09  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  09  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  09  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  09  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  09  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  09  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  09  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  09  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  09  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  09  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  09  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  09  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  09  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  09  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  09  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  09  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  09  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  09  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  09  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  09  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  09  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  09  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  09  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  09  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  09  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  09  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  09  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  09  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  09  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  09  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  09  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  09  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  09  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  09  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  09  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  09  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  09  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  09  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  09  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  09  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  09  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  09  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  09  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  09  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  09  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  09  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  09  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  09  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  09  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  09  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  09  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  09  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  09  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  09  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  09  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  09  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  09  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  09  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  09  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  09  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  09  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  09  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  09  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  09  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  09  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  09  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  09  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  09  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  09  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  09  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  09  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  09  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  09  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  09  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  09  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  09  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  09  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  09  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  09  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  09  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  09  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  09  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  09  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  09  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  09  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  09  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  09  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  09  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  09  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  09  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  09  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  09  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  09  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  09  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  09  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  09  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  09  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  09  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  09  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  09  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  09  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  09  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  09  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  09  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  09  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  09  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  09  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  09  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  09  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  09  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  09  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  09  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  09  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  09  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  09  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  09  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  09  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  09  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  09  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  09  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  09  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  09  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  09  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  09  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  09  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  28  01  7D  0A  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  28  01  7D  0A  01  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  61  01  7D  0A  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  61  01  7D  0A  01  19  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  62  01  7D  0A  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  62  01  7D  0A  01  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  63  01  7D  0A  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  63  01  7D  0A  01  14  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  64  01  7D  0A  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  64  01  7D  0A  01  1A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6B  01  7D  0A  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6B  01  7D  0A  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6C  01  7D  0A  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6C  01  7D  0A  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  01  7D  0A  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  01  7D  0A  01  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  01  7D  0A  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  01  7D  0A  01  07  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  01  7D  0A  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  01  7D  0A  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  01  7D  0A  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  01  7D  0A  01  31  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  01  7D  0A  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  01  7D  0A  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  14  01  7D  0A  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  14  01  7D  0A  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  15  01  7D  0A  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  15  01  7D  0A  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  16  01  7D  0A  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  16  01  7D  0A  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  17  01  7D  0A  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  17  01  7D  0A  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0A  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0A  01  01  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0A  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0A  01  01  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0A  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0A  01  11  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0A  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0A  01  11  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0A  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0A  01  21  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0A  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0A  01  21  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0A  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0A  01  31  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0A  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0A  01  31  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0A  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0A  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0A  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0A  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0A  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0A  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0A  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0A  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0A  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0A  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0A  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0A  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0A  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0A  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0A  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0A  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0A  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0A  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0A  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0A  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0A  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0A  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0A  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0A  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0A  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0A  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0A  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0A  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0A  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0A  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0A  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0A  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0A  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0A  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0A  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0A  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0A  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0A  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0A  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0A  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0A  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0A  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0A  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0A  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0A  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0A  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0A  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0A  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0A  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0A  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0A  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0A  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0A  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0A  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0A  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0A  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0A  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0A  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0A  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0A  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0A  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0A  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0A  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0A  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0A  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0A  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0A  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0A  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0A  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0A  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0A  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0A  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0A  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0A  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0A  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0A  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0A  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0A  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0A  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0A  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0A  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0A  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0A  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0A  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0A  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0A  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0A  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0A  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0A  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0A  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0A  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0A  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0A  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0A  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0A  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0A  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0A  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0A  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0A  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0A  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0A  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0A  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0A  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0A  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0A  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0A  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0A  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0A  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0A  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0A  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0A  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0A  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0A  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0A  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0A  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0A  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0A  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0A  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0A  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0A  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0A  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0A  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0A  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0A  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0A  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0A  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0A  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0A  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0A  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0A  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0A  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0A  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0A  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0A  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0A  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0A  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0A  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0A  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0A  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0A  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0A  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0A  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0A  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0A  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  28  01  7D  0B  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  28  01  7D  0B  01  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  61  01  7D  0B  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  61  01  7D  0B  01  19  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  62  01  7D  0B  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  62  01  7D  0B  01  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  63  01  7D  0B  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  63  01  7D  0B  01  14  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  64  01  7D  0B  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  64  01  7D  0B  01  1A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6B  01  7D  0B  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6B  01  7D  0B  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6C  01  7D  0B  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6C  01  7D  0B  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  01  7D  0B  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  01  7D  0B  01  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  01  7D  0B  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  01  7D  0B  01  07  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  01  7D  0B  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  01  7D  0B  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  01  7D  0B  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  01  7D  0B  01  31  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  01  7D  0B  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  01  7D  0B  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  14  01  7D  0B  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  14  01  7D  0B  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  15  01  7D  0B  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  15  01  7D  0B  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  16  01  7D  0B  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  16  01  7D  0B  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  17  01  7D  0B  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  17  01  7D  0B  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0B  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0B  01  01  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0B  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0B  01  01  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0B  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0B  01  11  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0B  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0B  01  11  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0B  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0B  01  21  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0B  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0B  01  21  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0B  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0B  01  31  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0B  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0B  01  31  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0B  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0B  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0B  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0B  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0B  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0B  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0B  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0B  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0B  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0B  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0B  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0B  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0B  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0B  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0B  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0B  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0B  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0B  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0B  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0B  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0B  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0B  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0B  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0B  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0B  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0B  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0B  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0B  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0B  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0B  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0B  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0B  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0B  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0B  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0B  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0B  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0B  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0B  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0B  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0B  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0B  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0B  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0B  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0B  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0B  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0B  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0B  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0B  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0B  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0B  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0B  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0B  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0B  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0B  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0B  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0B  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0B  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0B  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0B  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0B  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0B  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0B  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0B  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0B  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0B  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0B  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0B  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0B  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0B  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0B  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0B  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0B  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0B  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0B  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0B  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0B  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0B  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0B  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0B  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0B  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0B  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0B  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0B  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0B  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0B  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0B  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0B  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0B  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0B  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0B  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0B  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0B  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0B  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0B  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0B  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0B  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0B  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0B  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0B  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0B  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0B  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0B  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0B  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0B  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0B  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0B  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0B  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0B  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0B  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0B  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0B  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0B  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0B  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0B  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0B  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0B  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0B  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0B  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0B  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0B  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0B  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0B  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0B  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0B  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0B  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0B  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0B  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0B  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0B  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0B  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0B  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0B  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0B  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0B  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0B  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0B  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0B  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0B  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0B  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0B  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0B  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0B  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0B  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0B  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  28  01  7D  0C  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  28  01  7D  0C  01  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  61  01  7D  0C  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  61  01  7D  0C  01  19  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  62  01  7D  0C  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  62  01  7D  0C  01  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  63  01  7D  0C  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  63  01  7D  0C  01  14  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  64  01  7D  0C  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  64  01  7D  0C  01  1A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6B  01  7D  0C  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6B  01  7D  0C  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6C  01  7D  0C  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6C  01  7D  0C  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  01  7D  0C  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  01  7D  0C  01  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  01  7D  0C  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  01  7D  0C  01  07  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  01  7D  0C  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  01  7D  0C  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  01  7D  0C  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  01  7D  0C  01  31  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  01  7D  0C  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  01  7D  0C  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  14  01  7D  0C  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  14  01  7D  0C  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  15  01  7D  0C  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  15  01  7D  0C  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  16  01  7D  0C  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  16  01  7D  0C  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  17  01  7D  0C  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  17  01  7D  0C  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0C  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0C  01  01  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0C  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0C  01  01  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0C  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0C  01  11  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0C  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0C  01  11  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0C  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0C  01  21  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0C  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0C  01  21  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0C  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0C  01  31  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0C  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0C  01  31  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0C  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0C  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0C  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0C  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0C  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0C  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0C  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0C  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0C  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0C  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0C  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0C  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0C  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0C  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0C  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0C  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0C  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0C  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0C  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0C  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0C  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0C  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0C  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0C  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0C  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0C  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0C  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0C  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0C  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0C  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0C  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0C  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0C  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0C  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0C  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0C  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0C  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0C  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0C  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0C  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0C  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0C  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0C  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0C  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0C  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0C  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0C  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0C  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0C  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0C  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0C  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0C  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0C  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0C  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0C  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0C  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0C  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0C  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0C  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0C  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0C  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0C  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0C  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0C  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0C  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0C  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0C  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0C  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0C  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0C  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0C  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0C  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0C  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0C  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0C  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0C  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0C  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0C  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0C  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0C  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0C  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0C  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0C  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0C  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0C  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0C  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0C  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0C  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0C  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0C  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0C  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0C  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0C  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0C  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0C  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0C  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0C  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0C  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0C  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0C  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0C  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0C  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0C  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0C  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0C  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0C  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0C  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0C  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0C  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0C  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0C  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0C  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0C  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0C  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0C  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0C  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0C  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0C  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0C  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0C  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0C  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0C  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0C  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0C  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0C  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0C  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0C  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0C  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0C  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0C  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0C  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0C  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0C  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0C  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0C  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0C  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0C  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0C  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0C  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0C  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0C  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0C  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0C  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0C  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  28  01  7D  0D  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  28  01  7D  0D  01  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  61  01  7D  0D  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  61  01  7D  0D  01  19  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  62  01  7D  0D  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  62  01  7D  0D  01  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  63  01  7D  0D  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  63  01  7D  0D  01  14  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  64  01  7D  0D  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  64  01  7D  0D  01  1A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6B  01  7D  0D  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6B  01  7D  0D  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6C  01  7D  0D  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6C  01  7D  0D  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  01  7D  0D  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  01  7D  0D  01  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  01  7D  0D  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  01  7D  0D  01  07  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  01  7D  0D  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  01  7D  0D  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  01  7D  0D  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  01  7D  0D  01  31  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  01  7D  0D  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  01  7D  0D  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  14  01  7D  0D  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  14  01  7D  0D  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  15  01  7D  0D  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  15  01  7D  0D  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  16  01  7D  0D  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  16  01  7D  0D  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  17  01  7D  0D  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  17  01  7D  0D  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0D  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0D  01  01  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0D  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0D  01  01  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0D  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0D  01  11  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0D  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0D  01  11  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0D  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0D  01  21  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0D  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0D  01  21  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0D  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0D  01  31  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0D  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0D  01  31  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0D  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0D  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0D  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0D  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0D  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0D  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0D  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0D  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0D  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0D  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0D  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0D  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0D  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0D  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0D  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0D  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0D  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0D  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0D  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0D  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0D  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0D  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0D  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0D  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0D  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0D  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0D  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0D  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0D  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0D  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0D  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0D  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0D  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0D  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0D  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0D  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0D  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0D  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0D  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0D  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0D  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0D  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0D  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0D  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0D  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0D  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0D  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0D  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0D  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0D  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0D  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0D  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0D  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0D  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0D  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0D  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0D  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0D  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0D  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0D  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0D  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0D  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0D  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0D  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0D  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0D  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0D  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0D  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0D  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0D  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0D  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0D  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0D  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0D  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0D  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0D  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0D  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0D  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0D  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0D  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0D  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0D  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0D  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0D  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0D  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0D  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0D  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0D  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0D  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0D  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0D  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0D  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0D  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0D  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0D  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0D  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0D  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0D  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0D  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0D  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0D  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0D  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0D  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0D  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0D  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0D  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0D  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0D  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0D  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0D  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0D  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0D  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0D  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0D  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0D  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0D  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0D  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0D  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0D  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0D  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0D  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0D  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0D  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0D  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0D  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0D  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0D  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0D  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0D  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0D  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0D  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0D  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0D  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0D  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0D  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0D  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0D  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0D  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0D  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0D  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0D  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0D  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0D  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0D  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  28  01  7D  0E  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  28  01  7D  0E  01  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  61  01  7D  0E  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  61  01  7D  0E  01  19  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  62  01  7D  0E  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  62  01  7D  0E  01  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  63  01  7D  0E  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  63  01  7D  0E  01  14  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  64  01  7D  0E  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  64  01  7D  0E  01  1A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6B  01  7D  0E  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6B  01  7D  0E  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6C  01  7D  0E  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6C  01  7D  0E  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  01  7D  0E  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  01  7D  0E  01  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  01  7D  0E  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  01  7D  0E  01  07  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  01  7D  0E  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  01  7D  0E  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  01  7D  0E  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  01  7D  0E  01  31  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  01  7D  0E  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  01  7D  0E  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  14  01  7D  0E  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  14  01  7D  0E  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  15  01  7D  0E  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  15  01  7D  0E  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  16  01  7D  0E  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  16  01  7D  0E  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  17  01  7D  0E  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  17  01  7D  0E  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0E  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0E  01  01  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0E  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0E  01  01  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0E  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0E  01  11  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0E  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0E  01  11  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0E  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0E  01  21  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0E  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0E  01  21  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0E  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0E  01  31  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0E  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0E  01  31  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0E  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0E  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0E  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0E  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0E  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0E  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0E  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0E  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0E  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0E  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0E  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0E  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0E  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0E  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0E  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0E  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0E  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0E  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0E  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0E  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0E  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0E  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0E  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0E  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0E  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0E  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0E  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0E  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0E  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0E  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0E  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0E  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0E  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0E  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0E  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0E  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0E  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0E  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0E  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0E  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0E  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0E  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0E  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0E  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0E  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0E  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0E  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0E  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0E  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0E  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0E  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0E  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0E  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0E  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0E  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0E  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0E  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0E  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0E  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0E  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0E  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0E  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0E  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0E  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0E  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0E  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0E  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0E  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0E  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0E  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0E  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0E  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0E  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0E  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0E  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0E  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0E  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0E  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0E  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0E  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0E  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0E  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0E  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0E  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0E  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0E  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0E  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0E  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0E  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0E  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0E  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0E  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0E  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0E  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0E  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0E  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0E  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0E  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0E  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0E  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0E  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0E  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0E  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0E  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0E  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0E  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0E  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0E  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0E  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0E  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0E  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0E  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0E  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0E  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0E  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0E  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0E  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0E  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0E  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0E  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0E  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0E  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0E  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0E  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0E  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0E  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0E  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0E  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0E  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0E  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0E  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0E  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0E  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0E  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0E  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0E  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0E  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0E  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0E  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0E  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0E  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0E  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0E  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0E  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  28  01  7D  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  28  01  7D  0F  01  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  61  01  7D  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  61  01  7D  0F  01  19  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  62  01  7D  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  62  01  7D  0F  01  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  63  01  7D  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  63  01  7D  0F  01  14  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  64  01  7D  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  64  01  7D  0F  01  1A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6B  01  7D  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6B  01  7D  0F  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6C  01  7D  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6C  01  7D  0F  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  01  7D  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  01  7D  0F  01  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  01  7D  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  01  7D  0F  01  07  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  01  7D  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  01  7D  0F  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  01  7D  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  01  7D  0F  01  31  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  01  7D  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  01  7D  0F  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  14  01  7D  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  14  01  7D  0F  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  15  01  7D  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  15  01  7D  0F  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  16  01  7D  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  16  01  7D  0F  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  17  01  7D  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  17  01  7D  0F  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0F  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0F  01  01  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0F  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0F  01  01  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0F  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0F  01  11  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0F  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0F  01  11  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0F  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0F  01  21  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0F  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0F  01  21  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  0F  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  0F  01  31  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  0F  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  0F  01  31  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0F  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0F  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0F  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0F  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0F  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0F  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0F  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0F  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0F  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0F  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0F  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0F  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0F  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0F  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0F  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0F  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0F  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0F  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0F  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0F  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0F  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0F  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0F  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0F  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0F  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0F  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0F  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0F  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0F  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0F  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0F  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0F  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0F  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0F  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0F  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0F  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0F  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0F  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0F  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0F  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0F  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0F  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0F  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0F  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0F  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0F  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0F  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0F  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0F  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0F  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0F  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0F  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0F  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0F  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0F  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0F  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0F  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0F  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0F  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0F  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0F  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0F  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0F  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0F  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0F  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0F  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0F  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0F  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0F  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0F  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0F  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0F  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0F  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0F  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0F  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0F  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0F  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0F  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0F  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0F  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0F  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0F  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0F  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0F  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0F  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0F  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0F  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0F  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0F  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0F  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0F  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0F  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0F  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0F  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0F  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0F  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0F  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0F  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0F  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0F  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0F  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0F  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0F  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0F  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0F  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0F  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0F  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0F  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0F  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0F  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0F  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0F  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  0F  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  0F  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0F  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0F  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0F  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0F  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  0F  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  0F  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0F  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0F  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0F  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0F  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  0F  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  0F  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0F  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0F  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0F  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0F  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  0F  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  0F  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0F  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0F  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0F  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0F  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  0F  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  0F  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0F  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0F  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0F  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0F  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  0F  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  0F  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  28  01  7D  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  28  01  7D  10  01  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  61  01  7D  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  61  01  7D  10  01  19  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  62  01  7D  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  62  01  7D  10  01  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  63  01  7D  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  63  01  7D  10  01  14  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  64  01  7D  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  64  01  7D  10  01  1A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6B  01  7D  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6B  01  7D  10  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6C  01  7D  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6C  01  7D  10  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  01  7D  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  01  7D  10  01  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  01  7D  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  01  7D  10  01  07  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  01  7D  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  01  7D  10  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  01  7D  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  01  7D  10  01  31  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  01  7D  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  01  7D  10  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  14  01  7D  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  14  01  7D  10  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  15  01  7D  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  15  01  7D  10  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  16  01  7D  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  16  01  7D  10  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  17  01  7D  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  17  01  7D  10  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  10  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  10  01  01  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  10  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  10  01  01  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  10  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  10  01  11  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  10  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  10  01  11  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  10  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  10  01  21  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  10  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  10  01  21  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7D  10  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7D  10  01  31  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7D  10  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7D  10  01  31  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  10  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  10  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  10  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  10  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  10  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  10  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  10  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  10  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  10  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  10  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  10  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  10  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  10  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  10  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  10  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  10  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  10  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  10  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  10  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  10  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  10  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  10  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  10  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  10  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  10  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  10  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  10  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  10  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  10  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  10  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  10  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  10  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  10  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  10  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  10  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  10  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  10  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  10  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  10  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  10  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  10  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  10  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  10  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  10  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  10  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  10  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  10  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  10  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  10  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  10  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  10  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  10  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  10  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  10  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  10  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  10  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  10  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  10  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  10  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  10  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  10  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  10  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  10  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  10  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  10  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  10  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  10  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  10  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  10  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  10  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  10  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  10  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  10  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  10  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  10  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  10  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  10  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  10  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  10  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  10  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  10  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  10  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  10  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  10  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  10  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  10  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  10  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  10  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  10  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  10  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  10  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  10  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  10  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  10  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  10  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  10  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  10  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  10  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  10  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  10  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  10  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  10  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  10  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  10  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  10  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  10  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  10  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  10  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  10  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  10  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  10  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  10  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7D  10  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7D  10  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  10  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  10  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  10  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  10  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7D  10  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7D  10  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  10  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  10  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  10  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  10  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7D  10  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7D  10  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  10  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  10  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  10  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  10  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7D  10  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7D  10  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  10  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  10  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  10  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  10  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7D  10  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7D  10  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  10  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  10  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  10  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  10  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7D  10  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7D  10  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  01  27  7E  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  01  27  7E  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  01  55  7E  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  01  55  7E  20  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  01  56  7E  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  01  56  7E  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  01  7A  7E  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  01  7A  7E  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  01  01  3B  7E  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  02  01  3B  7E  0C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7E  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7E  01  01  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7E  02  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7E  02  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7E  03  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7E  03  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7E  04  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7E  04  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7E  05  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7E  05  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7E  06  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7E  06  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7E  07  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7E  07  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7E  08  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7E  08  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7E  09  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7E  09  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7E  0A  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7E  0A  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7E  0B  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7E  0B  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7E  0C  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7E  0C  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7E  0D  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7E  0D  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7E  0E  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7E  0E  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7E  0F  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7E  0F  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  57  01  7E  10  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  57  01  7E  10  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  28  01  7E  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  28  01  7E  01  01  02  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  61  01  7E  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  61  01  7E  01  01  19  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  62  01  7E  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  62  01  7E  01  01  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  63  01  7E  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  63  01  7E  01  01  14  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  64  01  7E  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  64  01  7E  01  01  1A  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6B  01  7E  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6B  01  7E  01  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6C  01  7E  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6C  01  7E  01  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  01  7E  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  01  7E  01  01  3C  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  01  7E  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  01  7E  01  01  07  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  01  7E  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  01  7E  01  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  01  7E  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  01  7E  01  01  31  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  01  7E  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  01  7E  01  01  64  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  14  01  7E  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  14  01  7E  01  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  15  01  7E  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  15  01  7E  01  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  16  01  7E  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  16  01  7E  01  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  17  01  7E  01  01  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  17  01  7E  01  01  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7E  01  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7E  01  01  01  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7E  01  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7E  01  01  01  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7E  01  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7E  01  01  11  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7E  01  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7E  01  01  11  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7E  01  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7E  01  01  21  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7E  01  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7E  01  01  21  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  30  03  7E  01  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  30  03  7E  01  01  31  10  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  31  03  7E  01  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  31  03  7E  01  01  31  10  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  0F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7E  01  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7E  01  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7E  01  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7E  01  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7E  01  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7E  01  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7E  01  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7E  01  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7E  01  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7E  01  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7E  01  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7E  01  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7E  01  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7E  01  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7E  01  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7E  01  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7E  01  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7E  01  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7E  01  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7E  01  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7E  01  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7E  01  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7E  01  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7E  01  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7E  01  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7E  01  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7E  01  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7E  01  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7E  01  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7E  01  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7E  01  01  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7E  01  01  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7E  01  02  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7E  01  02  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7E  01  03  01  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7E  01  03  01  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7E  01  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7E  01  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7E  01  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7E  01  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7E  01  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7E  01  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7E  01  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7E  01  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7E  01  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7E  01  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7E  01  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7E  01  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7E  01  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7E  01  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7E  01  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7E  01  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7E  01  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7E  01  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7E  01  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7E  01  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7E  01  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7E  01  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7E  01  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7E  01  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7E  01  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7E  01  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7E  01  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7E  01  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7E  01  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7E  01  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7E  01  01  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7E  01  01  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7E  01  02  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7E  01  02  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7E  01  03  11  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7E  01  03  11  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7E  01  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7E  01  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7E  01  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7E  01  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7E  01  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7E  01  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7E  01  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7E  01  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7E  01  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7E  01  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7E  01  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7E  01  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7E  01  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7E  01  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7E  01  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7E  01  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6F  03  7E  01  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6F  03  7E  01  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7E  01  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7E  01  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7E  01  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7E  01  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  70  03  7E  01  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  70  03  7E  01  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7E  01  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7E  01  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7E  01  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7E  01  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  71  03  7E  01  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  71  03  7E  01  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7E  01  01  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7E  01  01  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7E  01  02  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7E  01  02  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  32  03  7E  01  03  21  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  32  03  7E  01  03  21  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7E  01  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7E  01  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7E  01  02  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7E  01  02  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6D  03  7E  01  03  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6D  03  7E  01  03  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  1C  00  F7  |  Sysex
Out:  F0  00  20  6B  7F  42  0B  01  6E  03  7E  01  01  31  10  F7  |  Sysex
 In:  F0  00  20  6B  7F  42  0C  01  6E  03  7E  01  01  31  10  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  7F  F7  |  Sysex
 In:  F0  00  20  6B  7F  42 