# **InveighZero Parameters**

### Spoofing Related

|Parameter|Default|Valid Values|Description
|:-----------|:-----------|:-----------|:--------------------------------|
|__LLMNR__|Y|Y/N|Enable/Disable LLMNR spoofer.|
|__LLMNRTTL__|30 Seconds||LLMNR TTL in seconds for the response packet.| 
|__mDNS__|N|Y/N|Enable/Disable mDNS spoofing.|
|__mDNSTTL__|120 Seconds||mDNS TTL in seconds for the response packet.|
|__mDNSTypes__|QU|QU,QM|Comma separated list of mDNS types to spoof. Note that QM will send the response to 224.0.0.251.|
|__NBNS__|N|Y/N|Enable/Disable NBNS spoofer.|
|__NBNSTTL__|165 Seconds||NBNS TTL in seconds for the response packet.|
|__NBNSTypes__|00,20|00,03,20,1B|Comma separated list of NBNS types to spoof. Types include 00 = Workstation Service, 03 = Messenger Service, 20 = Server Service, 1B = Domain Name|
|__SpooferHostsIgnore__|||Comma separated list of requested hostnames to ignore when spoofing.|
|__SpooferHostsReply__|||Comma separated list of requested hostnames to respond to when spoofing with LLMNR and NBNS. Listed hostnames will override the whitelist created through SpooferLearning.|
|__SpooferIP__|Local IP||Response IP address for spoofing. This parameter is only necessary when redirecting victims to a system other than the Inveigh host.|
|__SpooferIPsIgnore__|||Comma separated list of source IP addresses to ignore when spoofing.|
|__SpooferIPsReply__|||Comma separated list of source IP addresses to respond to when spoofing.|
|__SpooferRepeat__|Y|Y/N|Enable/Disable repeated LLMNR/NBNS spoofs to a victim system after one user challenge/response has been captured.|