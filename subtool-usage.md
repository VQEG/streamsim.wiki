# Subtool Usage

Several components deliver the possibility to use sub tools. In the following a short introduction is given to some of them.

## Loss Trace Parser

The traffic manipulation tool @tc@ does not support by itself a possibility to generate loss traces. Thus the tool chain provides a sub tool which can go through the transmitted pcap-files and generate a loss trace.

### How does this work?

The trace parser compares two pcap files with the aid of @scapy@. For each packet the payload is compared with the payload of the next packets in the loss file. If a comparision of two packets succeeds (at a useful index), the packet is not lost, else it is lost.

Due to conformity reasons with the @telchemy@ output, the loss trace is noted in CSV-style, i.e. each row in the returned .csv-file represents a packet of the complete pcap file. If the value in this row is ```1```, the packet did not get lost. If the value is ```0```, the packet got lost.

These csv-files are stored in the ```outputPcapLoss``` folder under the same name than the appropriate loss pcap-file, but of course with the ```.csv``` file extenstion

### How can it be used?

If you want to use the trace parser, you have to define it in a separate tool option with the key word ```store_loss_traces```. In the following example the processing chain is called to process only the loss-insertion step and store the traces in this step.

``` bash
sudo [<PATH_TO_CHAIN>] chain.py insert_loss -s -to:los store_loss_traces
```

If you want to trace only the losses without doing a new loss insertion, you can use the following command:

``` bash
sudo [<PATH_TO_CHAIN>] chain.py insert_loss -s -to:los store_loss_traces trace_only
```

Note that if you will add an ```-y``` flag to your command this will enable also the trace parser to override his former outputs without asking.