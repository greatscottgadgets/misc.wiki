## Ubertooth

### ANT and ANT+ Protocol Monitoring

ANT is a widely used wireless protocol, often found in sporting equipment, ANT+ is an advanced version of the protocol that implements device profiles on top of ANT.  The goal of this project would be to add ANT and ANT+ protocol support to the Ubertooth One device. The project would consist of one or more of the following:

1. Passive ANT packet receiver, involving host code and firmware for the Ubertooth. (Language: mostly C)

2. Passive ANT+ reception, based on [1], extracting additional information such as device profiles and network layout. This will require extracting data from received ANT packets and displaying it appropriately, perhaps in Wireshark. (Language: preferably C, maybe Python)

3. ANT packet injection, using an Ubertooth to inject packets in to ANT connections. For timing reasons this will most likely need to be implemented in firmware on the Ubertooth. (Language:C)

## Daisho

### All-Channel Bluetooth Monitoring

Using Daisho as a high bandwidth Software Defined Radio platform, implement simultaneous passive monitoring of all 79 classic Bluetooth channels.  Daisho hardware, including a pre-release front-end module for 2.4 GHz radio reception, will be provided to the student by Great Scott Gadgets.  HDL for the Daisho FPGA and other software will be developed by the student.  The project may consist of one or more of the following phases:

1. Stream radio samples over USB 3.0 to the host computer. Post-process the data with gr-bluetooth and libbtbb and pass Basic Rate (BR) Bluetooth packets to Wireshark for analysis.

2. Implement Enhanced Data Rate (EDR) decoding in gr-bluetooth and libbtbb.

3. Channelize the 79 Bluetooth channels using a polyphase filter in the FPGA.

4. Implement a GFSK demodulator in the FPGA, instantiated 79 times, and stream demodulated Bluetooth baseband data to the host computer.

5. Perform packet detection (either on the FPGA or using libbtbb on the host computer) for real-time all-channel Basic Rate Bluetooth monitoring using the demodulated baseband data streams.

6. Implement EDR demodulation on the FPGA.  Fully monitor all classic Bluetooth (Basic Rate and EDR) packets on all 79 channels in real-time with packets visualized in Wireshark.

7. Implement Bluetooth Low Energy (LE) monitoring.  This will be very similar to Basic Rate monitoring.

A student well suited to this project would have some C experience, some FPGA experience, and some DSP experience.

potential mentor: Michael Ossmann

### Protocol Analysis Software?

Any Wireshark dissectors needed?
Anything that can be done differently than dumping into Wireshark?

## HackRF

### 802.11 on HackRF

## Other

### Advanced Signal Visualization

enhancements to Jared's software

### Pentoo on the Beagle Bone Black?

### PCIe stuff?