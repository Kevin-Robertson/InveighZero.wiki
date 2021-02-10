# **InveighZero Parameters**

### Spoofing Related

|Parameter|Default|Valid Values|Description
|:-----------|:-----------|:-----------|:--------------------------------|
|__DHCPv6__|N|Y/N|Enable/Disable DHCPv6 spoofer.|
|__DHCPv6DNSSuffix__|||DNS search suffix to include in DHCPv6 responses.|
|__DHCPv6RA__|30||DHCPv6 ICMPv6 router advertise interval. Set to 0 to disable.|
|__DNS__|Y|Y/N|Enable/Disable DNS spoofer.|
|__DNSHost__|||Fully qualified hostname to use SOA/SRV responses.|
|__DNSTTL__|30||DNS TTL in seconds for the response packet.| 
|__LLMNR__|Y|Y/N|Enable/Disable LLMNR spoofer.|
|__LLMNRv6__|Y|Y/N|Enable/Disable IPv6 LLMNR spoofer.|
|__LLMNRTTL__|30||LLMNR TTL in seconds for the response packet.| 
|__mDNS__|N|Y/N|Enable/Disable mDNS spoofing.|
|__mDNSTTL__|120||mDNS TTL in seconds for the response packet.|
|__mDNSQuestions__|QU, QM|QU, QM|Comma separated list of mDNS question types to spoof. Note that QM will send the response to 224.0.0.251.|
|__NBNS__|N|Y/N|Enable/Disable NBNS spoofer.|
|__NBNSTTL__|165||NBNS TTL in seconds for the response packet.|
|__NBNSTypes__|00,20|00, 03, 20, 1B|Comma separated list of NBNS types to spoof. Types include 00 = Workstation Service, 03 = Messenger Service, 20 = Server Service, 1B = Domain Name|
|__SpooferDomainssIgnore__|||Comma separated list of requested domains to ignore when spoofing with DNS.|
|__SpooferDomainssReply__|||Comma separated list of requested domains to respond to when spoofing with DNS.|
|__SpooferHostsIgnore__|||Comma separated list of requested hostnames to ignore when spoofing.|
|__SpooferHostsReply__|||Comma separated list of requested hostnames to respond to when spoofing with LLMNR and NBNS. Listed hostnames will override the whitelist created through SpooferLearning.|
|__SpooferIP__|Local IP||Response IP address for spoofing. This parameter is only necessary when redirecting victims to a system other than the Inveigh host.|
|__SpooferIPv6__|Local IPv6||IPv6 address for DHCPv6/LLMNR spoofing. This parameter is only necessary when redirecting victims to a system other than the Inveigh host.|
|__SpooferIPsIgnore__|||Comma separated list of source IP addresses to ignore when spoofing.|
|__SpooferIPsReply__|||Comma separated list of source IP addresses to respond to when spoofing.|
|__SpooferMACsIgnore__|||Comma separated list of MAC addresses to ignore when DHCPv6 spoofing.|
|__SpooferMACsReply__|||Comma separated list of MAC addresses to respond to when DHCPv6 spoofing.|
|__SpooferRepeat__|Y|Y/N|Enable/Disable repeated LLMNR/NBNS spoofs to a victim system after one user challenge/response has been captured.|

### HTTP/HTTPS/Proxy Related

|Parameter|Default|Valid Values|Description
|:-----------|:-----------|:-----------|:--------------------------------|
|__Challenge__|||16 character hex NTLM challenge for use with the HTTP listener. If left blank, a random challenge will be generated for each request. This will only be used for non-relay captures.|
|__HTTP__|Y|Y/N|Enable/Disable HTTP challenge/response capture.|
|__HTTPAuth__|NTLM|Anonymous, Basic, NTLM, NTLMNoESS|HTTP/HTTPS server authentication type. This setting does not apply to wpad.dat requests. NTLMNoESS turns off the 'Extended Session Security' flag during negotiation.|
|__HTTPBasicRealm__|||Realm name for Basic authentication. This parameter applies to both HTTPAuth and WPADAuth.  
|__HTTPIP__|0.0.0.0||IP address for the HTTP listener.|
|__HTTPPort__|80||TCP port for the HTTP listener.|
|__HTTPResponse__|||String or HTML to serve as the default HTTP/HTTPS response. This response will not be used for wpad.dat requests. This parameter will not be used if HTTPDir is set. Use PowerShell character escapes where necessary.|
|__Proxy__|N|Y/N|Enable/Disable proxy server authentication captures.|
|__ProxyAuth__|NTLM|Basic, NTLM, NTLMNoESS|Proxy server authentication type.|
|__ProxyIgnore__|Firefox||Comma separated list of keywords to use for filtering browser user agents. Matching browsers will not be sent the wpad.dat file used for capturing proxy authentications. Firefox does not work correctly with the proxy server failover setup. Firefox will be left unable to connect to any sites until the proxy is cleared. Remove "Firefox" from this list to attack Firefox. If attacking Firefox, consider setting -SpooferRepeat N to limit attacks against a single target so that victims can recover Firefox connectivity by closing and reopening.|
|__ProxyIP__|0.0.0.0||IP address for the proxy listener.| 
|__ProxyPort__|8492||TCP port for the proxy listener.|
|__WPADAuth__|NTLM|Anonymous, Basic, NTLM, NTLMNoESS|HTTP/HTTPS server authentication type for wpad.dat requests. Setting to Anonymous can prevent browser login prompts. NTLMNoESS turns off the 'Extended Session Security' flag during negotiation.|
|__WPADAuthIgnore__|Firefox||Comma separated list of keywords to use for filtering browser user agents. Matching browsers will be skipped for NTLM authentication. This can be used to filter out browsers like Firefox that display login popups for authenticated wpad.dat requests such as Firefox.|
|__WPADDirectHosts__|||Comma separated list of hosts to list as direct in the wpad.dat file. Listed hosts will not be routed through the defined proxy.|
|__WPADIP__|||Proxy server IP to be included in a basic wpad.dat response for WPAD enabled browsers. This parameter must be used with WPADPort.|
|__WPADPort__|||Proxy server port to be included in a basic wpad.dat response for WPAD enabled browsers. This parameter must be used with WPADIP.|
|__WPADResponse__|||wpad.dat file contents to serve as the wpad.dat response. This parameter will not be used if WPADIP and WPADPort are set. Use PowerShell character escapes where necessary.|

### Output Related

|Parameter|Default|Valid Values|Description
|:-----------|:-----------|:-----------|:--------------------------------|
|__ConsoleStatus__|N||Interval in minutes for displaying all unique captured hashes and credentials. This is useful for displaying full capture lists when running through a shell that does not have access to the support functions.|
|__ConsoleUnique__|Y|Y/N|Enable/Disable displaying challenge/response hashes for only unique IP, domain/hostname, and username combinations when real time console output is enabled.|
|__FileOutput__|Y|Y/N|Enable/Disable real time file output.|
|__FileOutputDirectory__|||Valid path to an output directory for log and capture files. FileOutput must also be enabled.|
|__FilePrefix__|Inveigh||String that is prefixed to logfiles written to disk. Files are written in format of prefix-Log.txt.
|__FileUnique__|Y|Y/N|Enable/Disable outputting challenge/response hashes for only unique IP, domain/hostname, and username combinations when real time file output is enabled.|
|__Pcap__|N|Y/N|Enable/Disable dumping IPv4 TCP/UDP packets to a pcap file or memory.|
|__PcapTCP__|139, 445||Comma separated list of TCP ports to filter which packets will be written to the pcap file. Use 'All' to capture on all ports.|
|__PcapUDP__|||Comma separated list of UDP ports to filter which packets will be written to the pcap file. Use 'All' to capture on all ports.|

## Miscellaneous  

|Parameter|Default|Valid Values|Description
|:-----------|:-----------|:-----------|:--------------------------------|
|__Elevated__|Y|Y/N|Set the privilege mode. Auto will determine if Inveigh is running with elevated privilege. If so, options that require elevated privilege can be used.|
|__Inspect__|||Switch to disable LLMNR, NBNS, HTTP, and SMB in order to only inspect LLMNR/NBNS traffic. 
|__IP__|||Local IP address for listening and packet sniffing. This IP address will also be used for spoofing if the SpooferIP parameter is not set.|
|__IPv6__|||Local IPv6 address for listening and packet sniffing. This IP address will also be. This IP address will also be used for spoofing if the SpooferIPv6 arg is not set..|
|__MachineAccounts__|N|Y/N|Enable/Disable showing NTLM challenge/response captures from machine accounts.   
|__SMB__|Y|Y/N|Enable/Disable SMB challenge/response capture. Warning, LLMNR/NBNS spoofing can still direct targets to the host system's SMB server. Block TCP ports 445/139 or kill the SMB services if you need to prevent login requests from being processed by the Inveigh host.|
|__RunCount__|||Number of NTLMv1/NTLMv2 captures to perform before auto-exiting.|
|__RunTime__|||Run time duration in minutes.|