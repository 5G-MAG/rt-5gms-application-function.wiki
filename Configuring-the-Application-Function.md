# Configuration of the 5GMS Application Function

**TODO: Intro**

## File Locations

## Configuration File Format

### M5 Interface Listening Address

### Application Servers

### Logging

### Referencing other files

The configuration file may also reference other files. If such a reference is made then the reference is either an absolute path or a relative path to file. If it is a relative path then it is relative to the location of the configuration file.

**Warning: Be careful when moving a `msaf.yaml` configuration file to a different directory in the filesystem as any relative
pathed properties will no longer point to the correct location and will either need to be changed or the referenced files will also need to be moved too to maintain their relative paths.**

The following properties may optionally contain relative paths:
- `msaf.certificates` - This is the JSON certificates index, see [Certificates Index](#certificates-index) for more details.
- `msaf.contentHostingConfiguration` - This is a ContentHostingConfiguration JSON object used to configure the 5GMS Application
  Server, see [ContentHostingConfiguration file](#contenthostingconfiguration-file) for more details.

#### ContentHostingConfiguration file

The hosting configuration to use comes from a ContentHostingConfiguration JSON object held in an external file. The file-path to this JSON file is stored in the `msaf.contentHostingConfiguration` property using an absolute or relative (to the `msaf.yaml` configuration file) file-path.

The ContentHostingConfiguration determines the configuration of the 5GMS Application Server including which certificates and keys to send to the Application Server.

#### Certificates Index

To test the distribution of media via secure HTTPS, the 5GMS Application Function (and at runtime the 5GMS Application Server which
will provide the hosting of the media) needs to be configured with one or more private key and public certificate pairs that can be
referenced from the ContentHostingConfiguration.

To provide this configuration the 5GMS Application Function, an index file is used to map certificateId values to a file containing the private key, public certificate and optionally any intermediate CA public certificates, all in PEM format. The index file itself contains a JSON object where the keys are the certificateIds as found in the COntentHostingConfiguration files and the values are the relative (to the index file) or absolute path to the PEM file.

The filename of this JSON index file is stored in the `msaf.certificates` property of the `msaf.yaml` configuration file as a relative (to the configuration file) or absolute path.

For a utility to quickly generate self-signed test certificates for a configuration please see the section below on [Generating Test Certificates](#generating-test-certificates).

## Generating Test Certificates

To make the generation of certificates easier for testing, a script is available in the `~/rt-5gms-application-function/subprojects/rt-common-shared/5gms/scripts/make_self_signed_certs.py` which will generate an appropriate set of self-signed test certificates. This script requires the `python3` and `openssl` commands to be present. The script executes in the `python3` environment and uses the `openssl` command to generate the PEM certificate and private key file.

If `openssl` or `python3` are not already installed then they can be installed from your system package manager, for example:

**Ubuntu/Debian and deviratives**
```bash
sudo apt -y install openssl python3
```

**RedHat/CentOS/Fedora/Rocky and derivatives**
```bash
sudo dnf -y install openssl python3
```

The `make_self_signed_certs.py` script takes two command line parameters, the first is the file-path for the ContentHostingConfiguration JSON file and the second is the file-path of the certificates index JSON file. The script will examine the ContentHostingConfiguration for the certificateIds that are referenced and will create the private key and public certificate in PEM format at the file-path referenced from the certificates index JSON file. The generated certificates are self-signed, valid for 30 days and will include the `canonicalDomainName` and any `domainNameAlias` values as Subject Alternative Names for the certificate.

For example:

```bash
~/rt-5gms-application-function/subprojects/rt-common-shared/5gms/scripts/make_self_signed_certs.py \
    ~/rt-5gms-application-function/examples/ContentHostingConfiguration_Big-Buck-Bunny_pull-ingest_https.json \
    ~/rt-5gms-application-function/examples/Certificates.json
```
