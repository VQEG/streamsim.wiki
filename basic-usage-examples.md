# Example: Basic usage

In the [basic usage guide](usage) several commands have been presented which can be executed with this tool. But what do these individual commands exactly mean? And when is it useful to use them? The hereby given tutorial will try to answer these questions.

## Requirements

This tutorial assumes that you have worked through the [setup example](setup-example) and the [configuration example](config-example). If you have not done it yet, here's a short summary:

After a successful tool installation at `/home/myuser/stream-sim` we have setup a new stream simulation project at `/home/myuser/proj1`. Within in the project's `srcVid` folder we put three videos: `vidA.avi`, `vidB.avi` and `vidC.avi`. With several configurations we were able to register these files in the project and set to encode them in H.265 at  bitrate of 1000, 2500 and 5000 bit/s. For simplicity's sake we did not apply a loss case yet and assumed in our configuration to have a lossless channel. The current tutorial will now show how to apply these settings in practice.

## How to execute the chain in general?

Basically we have now done everything to start the stream simulator. It is now to you if you want to execute the complete tool chain or stepwise. Let's assume, that we want to execute it completely. Then we do the following:

```bash
cd /home/myuser/stream-sim && sudo python chain.py -p ../proj1
```

If you remember the [setup example](setup-example), you can also do it the other way around:

```bash
cd /home/myuser/proj1 && sudo python ../stream-sim/chain.py
```

Of course there are further possibilities, but this is not the goal of this tutorial to list all of them. Find a way how you like to execute the chain. For simplicity's sake we assume that we have generally executed this command once at the beginning:

```bash
cd /home/myuser/stream-sim
```
 
So we are able to shorten our commands and will use the `-p` param in the future to set the path of our project where we want to apply the chain.

### Full, Single and Continuous mode

Until now we had executed the chain in full mode, i.e. calling `python chain.py -p /home/myuser/proj1` will execute all of the chain's [dedicated steps](behavioural-description). Think now about the possibility that you want to execute only a single step, e.g. the encoding. Therefore you need to deliver as an argument the name of the appropriate step to execute and additionally the `-s` option.

```bash
sudo python chain.py encode_videos -s -p ../proj1
```

If you will leave out the `-s` in this case the encoding will be executed only too, because it is the first step. But if the command would look like that,

```bash
sudo python chain.py insert_loss -p ../proj1
```

without the `-s` the chain will execute all step incl. the loss insertion, but will leave out the payload extraction and the decoding part.

In this short time you learned how to execute the complete chain, single steps of the chain and the complete chain from the beginning until a special stop point. With the following command you are able to execute it from a specific point until it's end:

```bash
sudo python chain.py insert_loss -c -p ../proj1
```

The `-c` option is hereby the key option, which stands for "contiuous" mode.

## Data Overwriting

Usually if you have executed an arbitrary simulation step one time and want to reexecute it, all files which have been already processed will be skipped. Sometimes this behaviour is useful in order to prevent unwanted data override, but sometimes it is required to cancel the old data and reset it with new ones.

Therefore you only need to add the `-y` option. E.g. if you executed the loss insertion one time (e.g. in single mode):

```bash
sudo python chain.py insert_loss -s -p ../proj1
```

And you want to re-execute it:

```bash
sudo python chain.py insert_loss -s -p ../proj1
```

Only unprocessed data will be processed. Already processed data will be skipped. But if you add the `-y` option ...

```bash
sudo python chain.py insert_loss -s -p ../proj1 -y
```

... all data will be processed and previous changes will be ignored.

In order to prevent that you forgot that you put in the `-y`, in each case when you use this option a message is displayed which you have to answer separately if you really want to use this override mode.

## Log everything in files

In the [setup example](setup-example) it was already mentioned, that each project folder contains a `log` folder. If you have executed one of the commands above you maybe noticed that you got a lot of log outputs on the screen, but not in the `log`-folder. This is a correct behaviour. If you want to reverse it (empty screen, but many data in the folder), you just need to add the `-l` option to you command. E.g.

```bash
sudo python chain.py insert_loss -s -p ../proj1 -l
```

will create a folder `insert_loss` in the `log` folder where you can see different files named by the tools and ids which where processed in this step containing the appropriate log information.

## Applying filters

Sometimes it happens that you do not want to process the tool chain for the complete configuration. In this case you can apply filters. These filters enable you to process the chain

* only for selected sources,
* for all sources except several select ones,
* only for selected HRCs,
* for all HRCs except several selected ones or
* a combination of one the four previous possibilities.

If you want e.g. to process the previous command **only** for the source with ID 0, you can do the following:

```bash
sudo python chain.py insert_loss -s -p ../proj1 -l -f src.id=0
```

If you want to extend the filter and process **for all** sources, **but not** the one with ID = 0, you can invert the filter with a leading minus symbol:

```bash
sudo python chain.py insert_loss -s -p ../proj1 -l -f src.id=-0
```

If you need to filter **additionally** for a specific HRC, e.g. with ID = 1001, then the command could look like the following:

```bash
sudo python chain.py insert_loss -s -p ../proj1 -l -f src.id=-0 hrc.id=1001
```

If you e.g. want to execute the chain **for all** sources and HRCs, **without** the HRCs with the IDs = 1001 and 1002 the command could look like the following:

```bash
sudo python chain.py insert_loss -s -p ../proj1 -l -f hrc.id=-1001,1002
```

> `[TIP]` If you want to negate a filter, just add a minus symbol ("`-`") in front of the arguments list. The minus will invert the meaning of the filter completely, no matter how many arguments are given. One minus in the front is enough!

Consequently if you want to execute the chain **only** for those HRCs, you have to remove the negation symbol:

```bash
sudo python chain.py insert_loss -s -p ../proj1 -l -f hrc.id=1001,1002
```