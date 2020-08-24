# mmsctl

## Get some information

`mmsctl config show`

```

```

## Send a message

`mmsctl client post product --type created --source ecflow-nwp --product <UUID> or <alias> --file <path>/meps_det_2_5km_20200821T06Z.ncml`

We need a list of the aliases somewhere, preferably from the metadata catalogue.
Metadata could be either fetched from the file or given as arguments.
