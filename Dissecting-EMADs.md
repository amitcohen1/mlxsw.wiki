The driver communicates with the device using Ethernet packets called [Ethernet
Management Datagrams (EMADs)][1]. As of Linux 4.8, it has become possible to
monitor all messages sent between the driver and the device using a kernel
tracepoint called `devlink:devlink_hwmsg`.

For debugging, we can record the EMADs to a pcap file and dissect them
using Wireshark.

This wiki page describes step by step how to record the packets and
dissect them.

Record EMADs:
-------------

Using a simple Python script called devlink-hwmsg.py it is possible to
hook on the tracepoint devlink:devlink_hwmsg and convert the generated
events into a PCAP file.
Using another Python script called bwz.py it is possible to filter the
data and write the packets only, without TLV headers.

The scripts may be found in the following repository in Debugging/EMADs folder:
```
switch$ git clone https://github.com/Mellanox/mlxsw.git
```
Connect to the switch and run:
```
switch$ ./devlink-hwmsg.py | ./bwz.py -s buf -w emad.pcap -t 1
```
This command will record the EMADs into emad.pcap with LINKTYPE=1 (i.e.,
Ethernet) in the pcap header.

For more information about devlink-hwmsg.py and bwz.py, read [Hardware
Messages Monitoring][2] page.

Dissect packets with Wireshark:
-------------------------------
### Load EMAD dissector to Wireshark (should be done once):
Our dissector may be found in the following repository in Debugging/EMADs
folder: https://github.com/Mellanox/mlxsw.git
The dissector is called "emad_dissector.lua"

#### For Windows users:
1. Download latest stable release of Wireshark. It can be found here:
   https://www.wireshark.org/download.html
2. Open Wireshark, click Help → About Wireshark
3. Go to 'Folders' tab
4. Copy the dissector to 'Personal Plugins' or 'Global Plugins' folder
5. Go to 'Plugins' tab
6. Make sure that emad_dissector appears in the list

#### For Linux users:
1. Download latest stable release of Wireshark:
```
$ sudo dnf install wireshark
```
2. Load the dissector in addition to the default Lua scripts:
```
$ wireshark -X lua_script:emad_dissector.lua
```
### Load pcap file and dissect the packets:

#### For Windows users:
1. Open Wireshark, click File → Open
2. Choose your pcap file

#### For Linux users:
```
$ wireshark -r emad.pcap
```

Now you can see the payload of each packet:
![figure 1](pictures/wireshark_1.png)

Filter packets by fields:
-------------------------
Wireshark allows filtering packets by their fields, For example you can
search all the packets with specific reg_id:
![figure 2](pictures/wireshark_2.png)

For more information, you can read Wireshark documentation:
https://wiki.wireshark.org/DisplayFilters


[1]: https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/commit/?id=4ec14b7634b298186f18f65d959354dc3c60e02c
[2]: https://github.com/Mellanox/mlxsw/wiki/Hardware-Messages-Monitoring
