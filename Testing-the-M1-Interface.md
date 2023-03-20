# Testing: M1 Interface

To prepare, follow the instructions for [local user building and installation](Testing-as-a-Local-User).

# Testing

These tests require a [5GMS Application Server](https://github.com/5G-MAG/rt-5gms-application-server) to be running. Please follow
the instructions to [build, install and run the 5GMS Application Server](https://github.com/5G-MAG/rt-5gms-application-server#readme) as a system service or the [instructions to run the AS as a local user](https://github.com/5G-MAG/rt-5gms-application-server/wiki/Development-and-Testing) for a temporary installation for testing.

## Test Provisioning Sessions

This will test the ability of the Application Function to allocate and retrieve information about provisioning session upon request by an Application Provider.

### Create provisioning sessions

1. Stop the Application Function if it is already running.

1. Remove previous configurations:

   ```bash
   rm -rf ~/rt-5gms-application-function/install/var/cache/rt-5gms/af/certificates
   ```

1. Start the Application Function:

   ```bash
   ~/rt-5gms-application-function/install/bin/open5gs-msafd
   ```

1. Create a single Provisioning Session:

   ```bash
   ~/rt-5gms-application-function/install/bin/m1-session new-provisioning-session -e MyAppId -a MyASPId
   ```

1. Check the Provisioning Session:

   ```bash
   ~/rt-5gms-application-function/install/bin/m1-session list -v
   ```

1. Create a second Provisioning Session:

   ```bash
   ~/rt-5gms-application-function/install/bin/m1-session new-provisioning-session -e MyAppId -a MyASPId
   ```

1. Check the Provisioning Sessions:

   ```bash
   ~/rt-5gms-application-function/install/bin/m1-session list -v
   ```
