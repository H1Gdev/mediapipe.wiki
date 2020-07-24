```
input_side_packet: "side_packet"
output_side_packet: "side_packet"
```

dynamic (not option)

- ConstantSidePacketCalculator
- SidePacketToStreamCalculator

#### Contract

- PacketTypeSet& InputSidePackets()
- const PacketTypeSet& InputSidePackets() const
- PacketTypeSet& OutputSidePackets()
- const PacketTypeSet& OutputSidePackets() const

#### Context

- const PacketSet& InputSidePackets() const;
- OutputSidePacketSet& OutputSidePackets();
