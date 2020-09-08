# mms

## Get some information

`mms config show`

## Send a message

### Implicitly defined
* production hub
* timestamp

### Needs to be defined (choices)
* path
* parent dataset
* short name (alternative_name, slug)

`mms post --ncfile meps_det_2_5km_20200821T06Z.ncml`

`mms post --type created --source ecflow-nwp --product <UUID> or <alias> --file <path>/meps_det_2_5km_20200821T06Z.ncml`
(post product is maybe redundant?, maybe only post)

We need a list of the aliases somewhere, preferably from the metadata catalogue.
Metadata could be either fetched from the file or given as arguments.

# alternative syntaxes

nr. 1 redis inspired
```
mms list-production-hubs
mms list-events
 mms subscribe-events
mms post-event --from-file=<blurgH>
mms post-event --data='{"name": "Arome Arctic"}'
```

nr. 2 kubectl inspired
```
mms list events
mms list production-hubs
```

nr. 3 azure and openstack inspired
```
mms events list
mms production-hub subscribe
```
