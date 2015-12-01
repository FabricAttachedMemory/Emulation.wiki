# The Machine 
**from Hewlett Packard Enterprise and HP Labs**

**The Machine** is a prototype system and architectural showcase built around memory-centric computing.  Much more background information can be found at [the official HP Labs website for The Machine](http://www.labs.hpe.com/research/themachine/)  This wiki provides more insight into the section of The Machine know as _Fabric-Attached Memory_; the [README of the actual repo](https://github.com/FabricAttachedMemory/Emulation) should make much more sense.   Finally you can clone the repo and create an emulation environment that mimics the fabric-attached memory of The Machine.

***
The Machine is a collection of up to eighty nodes; each node has both some private and shared resources.

* An SoC (and attached DRAM) runs copy of GNU/Linux derived from Debian Jessie
* Several terabytes of Non-Volatile Memory (NVM) which is byte-addressable
* Proprietary "bridge" ICs that tie all nodes together in the _memory fabric_


![Node hardware](https://github.com/FabricAttachedMemory/Emulation/blob/svgvspng/images/Node%20hardware.png)

The primary purpose of the bridge is to translate and route memory access from any SoC to any other node's NVM.  This is represented in the above diagram: the bridges on the top and middle nodes have been program to provide the top SoC with access to the middle node's NVM.

With the right settings multiple SoCs can "see" a common, global, byte-addressable load-store domain that can span dozens to hundreds of terabytes.   This is the **Fabric-Attached Memory** of The Machine.   

Note that the SoCs cannot see each other (or their DRAM) across the fabric.
