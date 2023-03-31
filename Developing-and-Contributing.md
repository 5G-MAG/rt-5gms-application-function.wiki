This page will contain information for developers and contributors or those wishing to develop or contribute to the project.

At the moment this is just a holding page.

# How to contribute

If you wish to contribute code to this project then you will first need sign the Contributor License Agreement (CLA). Only
individuals and/or companies with a signed CLA can contribute code. Please visit <https://developer.5g-mag.com/> and <https://www.5g-mag.com/license> for more details and to download the CLA form.

## Raising Issues

Anyone can raise issues against this project, you do not need to have signed the Contributor License Agreement (CLA) to do so.

## Submitting a pull request

**TODO: CLA, forking, rebasing and pull requests**

## Releases

### Release Process

**TODO: Details of the release process**
- Tagging for release candidates
- Period of RC testing (see [Testing release candidates](#testing-release-candidates))
- If there are blocking issues
  - Fix blockers
  - Create new release candidate
- ... otherwise
  - Package up the release
  - Announce the release on Slack and Google Groups

### Testing release candidates

**TODO: How releases are tested**

# Development

Follow the [Testing as a Local User](Testing-as-a-Local-User) page for setting up a test environment without requiring full
system installation.

# Testing

## APIs

- [Testing the M1 Interface](Testing-the-M1-Interface) (Introduced with v1.2.0 of the 5GMS Application Function)
- [Testing the M3 Interface](Testing-the-M3-Interface) (Introduced with v1.1.0 of the 5GMS Application Function)
- [Testing the M5 Interface](Testing-the-M5-Interface)

# Features

The following describes the features of the Application Function that have been inmplement, due to be implemented or not planned
yet.

## Implemented in latest release (v1.2.0)

- Interface at M1 (AP <=> AF)
  - Provisioning Sessions (TS 26.512 v17.3.0)
  - Content Protocols Discovery (TS 26.512 v17.3.0)
  - Server Certificates Provisioning (TS 26.512 v17.3.0)
  - Content Hosting Provisioning (TS 26.512 v17.3.0)
- Interface at M3 (AS <=> AF)
  - Server Certificates Provisioning
  - Content Hosting Provisioning
- Interface at M5 (UE <=> AF)
  - Service Access Information (TS 26.512 v17.3.0)

## Being worked on for pending releases

This is a list of features being worked on for upcoming releases (and who is primarily working on that feature):

- Data Collection AF ()
- Interface at M1 (AP <=> AF)
  - Uplift to v17.4.0 (BBC)
  - Policy Templates Provisioning (BBC)
  - Metrics Reporting Provisioning ()
- Interface at M5 (UE <=> AF)
  - Network Assistance (BBC)
  - Dynamic Policies (BBC)
  - Metrics Reporting ()
- Interface at R6 (AP <=> AF)
  - Metrics Report Events ()
- 5GMBS seamless switching ()

## Unimplemented

The following is a list of possible areas of the project to work on noting which interfaces each is for or where a component
resides:

- Direct Data Collection Client (UE)
- Interface at M1 (AP <=> AF)
  - Edge Computing integration
  - Content Preparation Template Provisioning
  - Consumption Reporting Provisioning
  - Event Data Processing Provisioning
- Interface at M3 (AS <=> AF)
  - Lifecycle management (heartbeat/registration/deregistration)
- Interface at M5 (UE <=> AF)
  - Consumption Reporting
- Interface at R4 (AS <=> AF)
  - Media Streaming Access Reporting
- Interface at R6 (AP <=> AF)
  - Consumption Report Events
  - Media Streaming Access Report Events
