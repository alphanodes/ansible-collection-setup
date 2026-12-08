# Ansible Role: nvidia_driver

An Ansible Role that installs the NVIDIA driver with the open kernel modules (compute-only, no desktop components) from the [CUDA repository of NVIDIA](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/latest/debian.html) on Debian servers.

## Role Variables

Available variables can be found in [defaults/main.yml](defaults/main.yml)

## Example Playbook

```yaml
    - hosts: all

      roles:
        - alphanodes.setup.nvidia_driver
```

## Reboot

The first installation and every driver update need a reboot: until then the loaded module and the installed libraries differ, and new CUDA processes fail. The role does not reboot the host, it prints a warning while they differ. Check the result with `nvidia-smi`. Lock an exact version with `nvidia_driver_pin` on production hosts, so that a routine `apt dist-upgrade` does not update the driver.

DKMS builds an unsigned module, so Secure Boot has to be off, or the module has to be signed with an enrolled key.
