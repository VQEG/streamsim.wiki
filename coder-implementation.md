# Implement new coders

To implement a valid coder the following steps have to be done:

1. Implement a valid coder class
* Registrate a coder id
* Implement coder link in coder list

## Implement a valid coder class

A valid coder in the toolchain extends the class ```AbstractCoder``` (```coder/abstractCoder.py```). It was built as an abstract class via [ABCMeta](https://docs.python.org/2/library/abc.html) to ensure that the class can not be initialized by itself and that further more each coder implements all the following methods:

* ```encode(encoding_set)```: This method is used to encode a source video via the given encoding set to the destination video.
* ```send_stream(protocol, server, port)```: This method is able to stream a source video via ```<protocol>://<server>:<port>```
* ```decode()```: This method decodes a source video to the destination

The implementation of the methods has no guidlines, but it is necessary that it will perform the tasks described above. The name of the coder class should follow the scheme ```<CoderId>Coder``` (camel-case).

## Register a coder id

In the HRC table for each hrc set a ```coding_id``` can be configured. This id will enable the toolchain to associate it with the implemented coder, so that it can be used by the chain's tools. For this purpose it is necessary that a good coding id will be generated for the new coder. The coding id has to be registered in the coder list (```coder/coderList.py```) and in the wiki ([Supported Coders](supported-coders).

## Implement coder link in coder list

Finally a connection has to be made between the coder and it's id. This can be done in the function ```__get_coder``` in ```coder/coderList.py```. The idea is that the coder class has to be imported **ONLY IF** it needs to be used. This will prevent useless redundant code imports. For that the following programming scheme has been established:

``` python
# <descriptive comment>
if coding_id == <CODING_ID>:
    from <coderName> import <CoderName>
    return CoderName(<optional_arguments, ...>)
```

****
## See also

* [Supported Coders](supported-coders)