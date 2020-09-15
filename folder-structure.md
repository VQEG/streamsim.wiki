# Folder structure

## Source Code

Beneath is given the folder structure of the project. Folders marked with ```SRC``` are source folders. Folder marked with ```DAT``` are data folders.

|Name|Type|Description|
|---|:---:|---|
|cmd|SRC|contains a library which handles operations on the command line|
|coder|SRC|implements a library of different HEVC Streaming coders|
|database|SRC|includes a generic library to handle data access to the configuration|
|pvs|SRC|library based on the database library to represent the configuration as class objects|
|tool|SRC|contains all tools of the processing chain|

## Data folders for toolchain run

The chain is executed on the following folder structure:

|Name|Type|Description|
|---|:---:|---|
|config|DAT|includes data for video configuration|
|srcVid|DAT|contains all source videos used in the processing chain|
|outputHevc|DAT|contains the source videos encoded according to the appropriate HRC files|
|outputPcap|DAT|contains the captured streams as PCAP files|
|outputPcapLoss|DAT|contains PCAP files from outputPcap, but with traffic manipulation (delay, loss)|
|outputPayload|DAT|contains subfolders which contain for each packet the payload build to a complete file|
|outputDecoded|DAT|contains the decoded videos from outputPayload|
|log|DAT|stored the logs made during a tool chain run|
