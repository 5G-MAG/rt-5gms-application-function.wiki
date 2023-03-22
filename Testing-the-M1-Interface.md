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
   ~/rt-5gms-application-function/install/bin/m1-session list
   ```

   This should list a single provisioning session.

1. Create a second Provisioning Session:

   ```bash
   ~/rt-5gms-application-function/install/bin/m1-session new-provisioning-session -e MyAppId -a MyASPId
   ```

1. Check the Provisioning Sessions:

   ```bash
   ~/rt-5gms-application-function/install/bin/m1-session list
   ```

   This should list the two provisioning sessions.

### Get details for a provisioning session

1. Stop the Application Function if it is already running.

1. Remove previous configurations:

   ```bash
   rm -rf ~/rt-5gms-application-function/install/var/cache/rt-5gms/af/certificates
   ```

1. Start the Application Function:

   ```bash
   ~/rt-5gms-application-function/install/bin/open5gs-msafd
   ```

1. Create a single Provisioning Session with Content Hosting Configuration

   ```bash
   ~/rt-5gms-application-function/install/bin/m1-session new-stream -e MyAppId -a MyASPId -n 'Big Buck Bunny' 'https://ftp.itec.aau.at/datasets/DASHDataset2014/BigBuckBunny/4sec/' 'BigBuckBunny_4s_onDemand_2014_05_09.mpd'
   ```

1. Check the Provisioning Session details:

   ```bash
   ~/rt-5gms-application-function/install/bin/m1-session list -v
   ```

   This will list the provisioing session showing the Content Hosting Configuration attached to it.

   For example:

   ```
   1c961622-c803-41ed-83c5-e304b44dbd7e:
     Certificates:
     ContentHostingConfiguration:
       Name: Big Buck Bunny
       Entry Point Path: BigBuckBunny_4s_onDemand_2014_05_09.mpd
       Ingest:
           Type: urn:3gpp:5gms:content-protocol:http-pull-ingest
           URL: https://ftp.itec.aau.at/datasets/DASHDataset2014/BigBuckBunny/4sec/
       Distributions:
         - URL: http://localhost/m4d/provisioning-session-1c961622-c803-41ed-83c5-e304b44dbd7e/
           Canonical Domain Name: localhost
   ```

### Delete a provisioning session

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
   ~/rt-5gms-application-function/install/bin/m1-session list
   ```

   This should list a single provisioning session.

1. Delete the Provisioning Session by Id:

   ```bash
   ~/rt-5gms-application-function/install/bin/m1-session del-stream -p ${provisioing_session_id}
   ```

   Where `${provisioing_session_id}` is the provisioing session id of the session that was created in the earlier step.

   For example:

   ```bash
   ~/rt-5gms-application-function/install/bin/m1-session del-stream -p 1c961622-c803-41ed-83c5-e304b44dbd7e
   ```

1. Check the Provisioning Session is deleted:

   ```bash
   ~/rt-5gms-application-function/install/bin/m1-session list
   ```

   There should be no provisioning sessions listed.

1. Create a single Provisioning Session with stream:

   ```bash
   ~/rt-5gms-application-function/install/bin/m1-session new-stream -e MyAppId -a MyASPId -n 'Test Stream' 'https://ftp.itec.aau.at/datasets/DASHDataset2014/BigBuckBunny/4sec/' 'BigBuckBunny_4s_onDemand_2014_05_09.mpd'
   ```

1. Check the Provisioning Session:

   ```bash
   ~/rt-5gms-application-function/install/bin/m1-session list -v
   ```

1. Delete the Provisioning Session by ingest URL and entry point path:

   ```bash
   ~/rt-5gms-application-function/install/bin/m1-session del-stream 'https://ftp.itec.aau.at/datasets/DASHDataset2014/BigBuckBunny/4sec/' 'BigBuckBunny_4s_onDemand_2014_05_09.mpd'
   ```

1. Check the Provisioning Session is deleted:

   ```bash
   ~/rt-5gms-application-function/install/bin/m1-session list
   ```

   There should be no provisioning sessions listed.

## Server Certificates

### Create Server Certificates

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

1. Create a certificate:

   ```bash
   ~/rt-5gms-application-function/install/bin/m1-session new-certificate -p ${provisioning_session_id}
   ```

   Where `${provisioing_session_id}` is the provisioing session id of the session that was created in the previous step.

1. Check the Provisioning Session:

   ```bash
   ~/rt-5gms-application-function/install/bin/m1-session list -v
   ```

   The output should show a provisioning session with a single certificate where the subject and issuer of the certificate are
   identical.

   For example:

   ```
   40b75340-c8a3-41ed-9d6e-cbf27240da7a:
     Certificates:
       4fff7e04-c8a3-41ed-9d6e-cbf27240da7a:
         Serial = 723264618754945153424478507276304617300583059881
         Not before = 2023-03-22 11:18:46+00:00
         Not after = 2023-06-20 11:18:46+00:00
         Subject = C=GB,L=London,CN=localhost
                   key=C2:56:2C:A6:D7:B3:AE:C7:3A:2C:18:9D:5B:2A:EB:62:C0:7E:35:05
         Issuer = C=GB,L=London,CN=localhost
                  key=C2:56:2C:A6:D7:B3:AE:C7:3A:2C:18:9D:5B:2A:EB:62:C0:7E:35:05
         Subject Alternative Names:
           DNS:localhost
     ContentHostingConfiguration:
       Not defined
   '''

   This shows that for provisioning session 40b75340-c8a3-41ed-9d6e-cbf27240da7a there is a certificate with id
   4fff7e04-c8a3-41ed-9d6e-cbf27240da7a lasting for 90 days from 22nd Mar 2023. The "Subject" and "Issuer" both have the same
   designated name ("C=GB,L=London,CN=localhost") and key hash, showing that this is a self signed certificate. The
   "Subject Alternative Names" contains one "DNS" entry for the canonical name of the 5GMS Application Server.

1. Create a certificate with a domain name:

   ```bash
   ~/rt-5gms-application-function/install/bin/m1-session new-certificate -p ${provisioning_session_id} -d as.example.com
   ```

   Since a domain name was requested, the `m1-session` tool will request a CSR from the 5GMS Application Function and sign it
   itself.

1. Check the Provisioning Session:

   ```bash
   ~/rt-5gms-application-function/install/bin/m1-session list -v
   ```

   The output should now show an extra certificate on the provisioning session.

   For example:

   ```
   40b75340-c8a3-41ed-9d6e-cbf27240da7a:
     Certificates:
       4fff7e04-c8a3-41ed-9d6e-cbf27240da7a:
         Serial = 723264618754945153424478507276304617300583059881
         Not before = 2023-03-22 11:18:46+00:00
         Not after = 2023-06-20 11:18:46+00:00
         Subject = C=GB,L=London,CN=localhost
                   key=C2:56:2C:A6:D7:B3:AE:C7:3A:2C:18:9D:5B:2A:EB:62:C0:7E:35:05
         Issuer = C=GB,L=London,CN=localhost
                  key=C2:56:2C:A6:D7:B3:AE:C7:3A:2C:18:9D:5B:2A:EB:62:C0:7E:35:05
         Subject Alternative Names:
           DNS:localhost
       8aa9e5ac-c8a9-41ed-9d6e-cbf27240da7a:
         Serial = 1
         Not before = 2023-03-22 12:03:22+00:00
         Not after = 2023-04-21 12:03:22+00:00
         Subject = CN=as.example.com,O=5G-MAG
                   key=37:62:38:E1:D2:18:23:90:A9:12:2A:C7:EF:5F:7E:F8:91:3A:89:8F
         Issuer = O=5G-MAG,CN=5G-MAG Reference Tools Local CA
                  key=B4:2F:13:EE:02:D0:34:75:C0:7B:9D:C7:67:6D:90:76:F5:A8:CC:EF
         Subject Alternative Names:
           DNS:as.example.com
           DNS:localhost
     ContentHostingConfiguration:
       Not defined
   ```

   This shows that there is now a second certificate (8aa9e5ac-c8a9-41ed-9d6e-cbf27240da7a) issued by
   "5G-MAG Reference Tools Local CA" and the Subject Common Name is the domain name alias used with the `-d` command line option
   when the certificate was created. The canonical domain name of the 5GMS Application Server is the second Subject Alternative
   Name. These certificates last for 30 days by default.

1. Reserve a certificate:

   ```bash
   ~/rt-5gms-application-function/install/bin/m1-session new-certificate -p ${provisioning_session_id} --csr
   ```

   The output includes the new certificate id and a CSR in PEM format.

1. Check the Provisioning Session:

    ```bash
   ~/rt-5gms-application-function/install/bin/m1-session list -v
   ```

   The output should now show a third certificate id but the certificate detail says "Certificate not yet uploaded".

   For example:

   ```
   40b75340-c8a3-41ed-9d6e-cbf27240da7a:
     Certificates:
       4fff7e04-c8a3-41ed-9d6e-cbf27240da7a:
         Serial = 723264618754945153424478507276304617300583059881
         Not before = 2023-03-22 11:18:46+00:00
         Not after = 2023-06-20 11:18:46+00:00
         Subject = C=GB,L=London,CN=localhost
                   key=C2:56:2C:A6:D7:B3:AE:C7:3A:2C:18:9D:5B:2A:EB:62:C0:7E:35:05
         Issuer = C=GB,L=London,CN=localhost
                  key=C2:56:2C:A6:D7:B3:AE:C7:3A:2C:18:9D:5B:2A:EB:62:C0:7E:35:05
         Subject Alternative Names:
           DNS:localhost
       8aa9e5ac-c8a9-41ed-9d6e-cbf27240da7a:
         Serial = 1
         Not before = 2023-03-22 12:03:22+00:00
         Not after = 2023-04-21 12:03:22+00:00
         Subject = CN=as.example.com,O=5G-MAG
                   key=37:62:38:E1:D2:18:23:90:A9:12:2A:C7:EF:5F:7E:F8:91:3A:89:8F
         Issuer = O=5G-MAG,CN=5G-MAG Reference Tools Local CA
                  key=B4:2F:13:EE:02:D0:34:75:C0:7B:9D:C7:67:6D:90:76:F5:A8:CC:EF
         Subject Alternative Names:
           DNS:as.example.com
           DNS:localhost
       2a118b8e-c8a7-41ed-9d6e-cbf27240da7a:
         Certificate not yet uploaded
     ContentHostingConfiguration:
       Not defined
   ```

   This shows that the 2a118b8e-c8a7-41ed-9d6e-cbf27240da7a certificate is waiting for a signed certificate to be uploaded.

### Output public certificate

**TODO:** Test where we create a certificate and then retrieve and display the certificate.

### Upload a public certificate

**TODO:** Test where we reserve a certificate and the fetch CSR for the new certificate, sign it, and upload the result.

## Content Protocol Discovery

### List the Content Protocols available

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

1. List the Content Protocols for the Provisioning Session

   ```bash
   ~/rt-5gms-application-function/install/bin/m1-session protocols -p ${provisioning_session_id}
   ```

   Where `${provisioing_session_id}` is the provisioing session id of the session that was created in the previous step.

   The available protocols will be listed.

   For example:

   ```
   Protocols for 40b75340-c8a3-41ed-9d6e-cbf27240da7a:
     Downlink:
       urn:3gpp:5gms:content-protocol:http-pull-ingest
     No uplink capability
     No geo-fencing capability
   ```

## Content Hosting Provisioning

### Add a Content Hosting Configuration without certificates

**TODO:**

### Add a Content Hosting Configuration which uses an existing certificate

**TODO:**

**Note:** the `new-stream` convenience command will do all three steps for you.
