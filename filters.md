# Appliable filters

In this section the appliable filters are presented:

## Source filters

Filters applying the processed sources start each time with the prefix @src.@. After the prefix the main filter key follows.

### Filtering sources with special ids

``` bash
src.id=<ID>
```

or

``` bash
src.id=<ID1>,<ID2>,...,<IDn>
```

processes the called tool(s) only for the filtered sources.

If you want to filter the other way round (leave out sources with given id), just put a minus (```-```) at the begin of the id number:

``` bash
src.id=-<ID>
```

or

``` bash
src.id=-<ID1>,<ID2>,...,<IDn>
```

Note that the minus will invert your filter for all ids named in this range!

## HRC filters

Filters applying the processed sources start each time with the prefix ```hrc.```. After the prefix the main filter key follows.

### Filtering HRC configurations with special ids

``` bash
hrc.id=<ID>
```

or

``` bash
hrc.ids=<ID1>,<ID2>,...,<IDn>
```

processes the called tool(s) only for the filtered HRC configurations.

If you want to filter the other way round (leave out HRCs with given id), just put a minus (```-```) at the begin of the id number.

``` bash
hrc.id=-<ID>
```

or

``` bash
hrc.id=-<ID1>,<ID2>,...,<IDn>
```

Note that the minus will invert your filter for all ids named in this range!