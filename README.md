# ActiveDirectorySIEMandTicketing
This lab demonstrates the deployment of an SIEM to signal events and a ticketing system to record, track, and document actions taken as a response of SIEM information.

I've decided to use Splunk as the SIEM of choice as it is most widely used in enterprise environments. To make this happen, we need a server VM, or SRV1, as Splunk is pretty resource heavy, and is generally ill-advised to be installed on the DC1 or PC1. To save on resources, I will be running Splunk on Ubuntu desktop. Then, we will install and setup Splunk's Universal Fowarder on PC1 and DC1.

Up to this point, PC1 and DC1 have been a part of the internal network config on VirtualBox. I can't let SRV1 use this, however, as it needs to be able to access the internet for updates and downloads, so internet communication is non-negotiable on that. I will be creating a virtual NAT network tying all three VMs together under a virtual network that can also communicate with the internet. To do this, create a NAT in VBox, and change all VM adapter 1's to the NAT Network. I will now check to see if they can still communicate with each other.
