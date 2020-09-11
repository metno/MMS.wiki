# mms

## Get some information

`mms config show`

## Send a message

### Implicitly defined
* production hub
* timestamp
* Product (name, can be derived from filename by removing timestamp)

### Needs to be defined (choices)
* path
* parent dataset

`mms post --file meps_det_2_5km_20200821T06Z.ncml`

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
