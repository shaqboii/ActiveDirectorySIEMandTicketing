# ActiveDirectorySIEMandTicketing
This lab demonstrates the deployment of an SIEM to signal events and a ticketing system to record, track, and document actions taken as a response of SIEM information.

I've decided to use Splunk as the SIEM of choice as it is most widely used in enterprise environments. To make this happen, we need a server VM, or SRV1, as Splunk is pretty resource heavy, and is generally ill-advised to be installed on the DC1 or PC1. To save on resources, I will be running Splunk on Ubuntu desktop. Then, we will install and setup Splunk's Universal Fowarder on PC1 and DC1.
