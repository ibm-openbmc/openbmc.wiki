# How to Update

Reference:
* [Updating OpenBMC Wiki](https://github.com/openbmc/openbmc/wiki/Debugging-OpenBMC#updating-openbmc)
* [Code Update Architecture Document](https://github.com/openbmc/docs/blob/master/architecture/code-update/code-update.md)

## Web UI Method

* Utilize the web UI: `https://<bmc_ip>`
* Menu: `Operations` -> `Firmware`

## Redfish Method

* [Redfish Update Commands](https://github.com/openbmc/docs/blob/master/REDFISH-cheatsheet.md#firmware-update)

## BMC Command Line Method

* Set the `/tmp/images/` directory to be writable. From the BMC command line, run:
```
chown -R root:wheel /tmp/images && chmod -R ug+w /tmp/images
```

* Use `scp` to copy the tar image to the BMC.

* To find the generated version id (8-character string), from the BMC command line, run:
```
ls /tmp/images/
```

* Replace `<version_id>` with the output from the previous step, from the BMC command line, run:
```busctl set-property xyz.openbmc_project.Software.BMC.Updater \
  /xyz/openbmc_project/software/<version_id> \
  xyz.openbmc_project.Software.Activation RequestedActivation s \
  xyz.openbmc_project.Software.Activation.RequestedActivations.Active
