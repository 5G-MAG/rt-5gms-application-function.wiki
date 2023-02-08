# Testing: M3 Interface

To prepare, follow the instructions for [local user building and installation](Testing-as-a-Local-User.md).

# Configuration

The Application Function is an M3 Client and most of the communication is only logged at the `debug` level. To properly see the M3 Interface interactions the configuration will need to set the minimum logging level to `debug` for the `msaf` domain. Therefore, before testing this interface make sure that the `msaf.yaml` configuration file has the following `logging` section:

```yaml
logging:
  level: debug
  domain: msaf
```

These tests need no special configuration settings.

The `msaf.yaml` file in use will be one of (in preference order):
- The file passed on the command line using the `-c` parameter.
- `${prefix}/etc/open5gs/msaf.yaml`

# Testing

These tests require a [5GMS Application Server](https://github.com/5G-MAG/rt-5gms-application-server) to be running. Please follow
the instructions to [build, install and run the 5GMS Application Server](https://github.com/5G-MAG/rt-5gms-application-server#readme).

**TODO: Describe a series of tests**

- Test simple http configuration
  - Only CHC configured
- Test http and https configuration
  - Both CHC and certificates configured
- Test synchronisation to AS state
  - Note that old CHC and certificate IDs are recovered from the AS before applying current configuration

