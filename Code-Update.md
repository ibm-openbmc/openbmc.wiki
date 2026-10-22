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
### P11 (and prior)

1. Set the `/tmp/images/` directory to be writable. From the BMC command line, run:
```
chown -R root:wheel /tmp/images && chmod -R ug+w /tmp/images
```

2. Use `scp` to copy the tar image to the BMC `/tmp/images/` directory. From an external linux computer, run:
```
scp <tar_image_file> service@<bmc_ip>:/tmp/images/
```

3. To find the generated version id (8-character string), from the BMC command line, run:
```
ls /tmp/images/
```

4. Replace `<version_id>` with the output from the previous step, from the BMC command line, run:
```
busctl set-property xyz.openbmc_project.Software.BMC.Updater \
  /xyz/openbmc_project/software/<version_id> \
  xyz.openbmc_project.Software.Activation RequestedActivation s \
  xyz.openbmc_project.Software.Activation.RequestedActivations.Active
```

5. Wait for the update to finish and reboot the BMC.

### P12 

1. Use `scp` to copy the tar image to the BMC `/tmp/` directory. From an external linux computer, run:
```
scp <tar_image_file> service@<bmc_ip>:/tmp/
```

2. Run the following to trigger a code update:
```
software-manager-tool --codeupdate /tmp/<tar_image_file>
```

3. Wait for the update to finish and reboot the BMC.

## Useful Commands
### Display running version

```
cat /etc/os-release
```

### Display non-running version

```
mkdir /tmp/b
mount /dev/disk/by-partlabel/rofs-b /tmp/b
cat /tmp/b/etc/os-release
```

### Switch to non-running image (boot from opposite partition)

1. Check the current bootside:
```
fw_printenv bootside
```

2. Set bootside to the opposite side:
```
fw_setenv bootside <a/b>
```

3. Reboot