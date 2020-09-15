# Behavioural description

The tool chain consists of mainly five basic steps: encoding, streaming, loss insertion, payload extraction and decoding. In the following sections these steps are explained in detail.

## 1: Video Encoding

As first step the tool encodes a sequence of videos located in a given folder ```srcVid```. The folder may contain an arbitrary number of video files, but only those registered in the source configuration will be encoded and processed in the whole chain. For each source file a unique id has to be specified and the source's name, so that the toolchain is able to address them. Usually as source files raw AVI-files are used.

During the encoding step, the toolchain goes through the linked HRC configuration (the link is done via a PVS Matrix) and figures out which coder implementation should be used to encode the video. The toolchain will then request the appropriate coder to encode the raw video with further Encoding Settings, which are referenced in the HRC table too.

The resulting encoded videos are stored in the appropriate codec data formats (e.g. .h264, .hevc) in the ```outputHevc```-folder.

## 2: Video Streaming

In the second step the chain streams the encoded videos from the ```outputHevc``` folder to the port 1234 on the localhost. The transmitted packets are recorded in a separate .pcap file which are located in the ```outputPcap```folder. In this step the chain supports three different streaming modes:

* ```mpegts-udp```: streaming via UDP in an MPEGTS container
* ```mpegts-rtp```: streaming via RTP in an MPEGTS container
* ```raw-rtp```: streaming via RTP without additional container

## 3: Loss insertion

The loss insertion step depends very strongly on the user's configurations. On the one hand it is possible to insert the loss offline, on the other hand error-prone network behaviour can be invoked online:

* If the online manipulation is selected the toolchain resends the captured packets and inserts the pre-configured loss and/or delay/jitter behaviour. The resulting stream is stored in a new packet capture file in the ```outputPcapLoss``` folder.
* If the offline manipulation is selected the toolchain will insert the loss offline based on the pre-captured packets from the ```outputPcap``` folder and dump the resulting stream in a new packet capture file in ```outputPcapLoss```.

The third step supports an extra feature to trace the packet loss for both settings via the ```store_loss_traces``` tool option. It is also possible to perform the tracing in a separate step on already existing packet capture files. Thus it is possible to rerun the chain without restreaming and/or loss-insertion in order to fill up the packet loss traces.

# 4: Payload Extraction

As the pre-last step of the chain, the payload of the manipulated packet captures is extracted in order to decode them in the chain's last step. The extracted payload is stored in the ```outputPayload``` folder. Thus it is possible to view the streamed content before the final decoding step.

# 5: Decode Loss

The last step of the toolchain performs the decoding operation based on the payload extracted in the chain's payload-extraction step. The decoding is processed by the pre-defined coder in the HRC configuration set and will decode the payload video back to raw video format. The resulting video is stored in the ```outputDecoded``` folder.

