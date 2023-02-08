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

# Test Simple HTTP Configuration

This will test the ability of the Application Function to configure an Application Server via the interface at M3 with a simple
HTTP (unencrypted) distribution. For this test a ContentHostingConfiguration is used which has no `certificateId` fields set in any `distributionConfiguration`.

1. Stop the Application Function if it is already running.

1. In the `~/rt-5gms-application-function/install/etc/open5gs/msaf.yaml` configuration file, change the value of the `msaf.contentHostingConfiguration` property to point to the example `ContentHostingConfiguration_Big-Buck-Bunny_pull-ingest.json` file

   For example, the YAML configuration file should contain:

   ```yaml
   msaf:
     contentHostingConfiguration: ../../../examples/ContentHostingConfiguration_Big-Buck-Bunny_pull-ingest.json
   ```

1. Start the Application Function, e.g.:

   ```bash
   ~/rt-5gms-application-function/install/bin/open5gs-msafd
   ```

1. The log output should indicate that the Application function:
   1. Requests a list of Server Certificates known by the Application Server
   1. Receives the response

      ```
      02/08 16:35:08.654: [msaf] DEBUG: [certificates] Method [GET] with Response [200] received (../src/5gmsaf/msaf-sm.c:1111)
      ```

   1. Requests the list of known provisioning session ids on the Application Server for ContentHostingConfigurations
   1. Receives the response

      ```
      02/08 16:35:08.658: [msaf] DEBUG: [content-hosting-configurations] Method [GET] with Response [200] for Content Hosting Configuration operation [(null)] (../src/5gmsaf/msaf-sm.c:888)
      ```

   1. Pushes a new ContentHostingConfiguration to the Application Server

      ```
      02/08 16:35:08.702: [msaf] DEBUG: M3 client: Sending POST method to Application Server [localhost] for Content Hosting Configuration:  [8cd3658e-a7ce-41ed-80d3-4d30e863de7f] (../src/5gmsaf/application-server-context.c:233)
      ```

   1. Receives a success (201) response back

      ```
      02/08 16:35:08.786: [msaf] DEBUG: [content-hosting-configurations] Method [POST] with Response [201] recieved for Content Hosting Configuration [8cd3658e-a7ce-41ed-80d3-4d30e863de7f] (../src/5gmsaf/msaf-sm.c:736)
      02/08 16:35:08.786: [msaf] DEBUG: Removing 8cd3658e-a7ce-41ed-80d3-4d30e863de7f from upload_content_hosting_configurations (../src/5gmsaf/msaf-sm.c:745)
      02/08 16:35:08.786: [msaf] DEBUG: Adding 8cd3658e-a7ce-41ed-80d3-4d30e863de7f to current_content_hosting_configurations (../src/5gmsaf/msaf-sm.c:747)
      ```

**TODO: other tests**
  - Only CHC configured
- Test http and https configuration
  - Both CHC and certificates configured
- Test synchronisation to AS state
  - Note that old CHC and certificate IDs are recovered from the AS before applying current configuration

