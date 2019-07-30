# **InveighZero Parameters**

### Spoofing Related

|Parameter|Default|Valid Values|Description
|:-----------|:-----------|:-----------|:--------------------------------|
|__ADIDNS__||Combo, NS, Wildcard|List of ADIDNS spoofing attacks. Combo looks at LLMNR/NBNS requests and adds a record to DNS if the same request is received from multiple systems. NS injects an NS record and if needed, a target record. This is primarily for the GQBL bypass for wpad. This attack can be used with Inveigh's DNS spoofer. Wildcard injects a wildcard record.|
|__ADIDNSACE__|Y|Y/N|Enable/Disable adding an 'Authenticated Users' full control ACE to any added records.|
|__ADIDNSCleanup__|Y|Y/N|Enable/Disable removing added ADIDNS records upon shutdown.|
|__ADIDNSCredential__|||PSCredential object that will be used with ADIDNS spoofing.|
|__ADIDNSDomain__|||The targeted domain in DNS format.|
|__ADIDNSDomainController__|||Domain controller to target. This parameter is mandatory on a non-domain attached system.|
|__ADIDNSForest__|||The targeted forest in DNS format.|
|__ADIDNSHostsIgnore__|||Comma separated list of hosts that will be ignored with ADIDNS spoofing.|
|__ADIDNSNSTarget__|wpad2||Target for the NS attacks NS record. An existing record can be used.|
|__ADIDNSPartition__|DomainDNSZones|DomainDNSZones, ForestDNSZones, System|The AD partition name where the zone is stored.|
|__ADIDNSThreshold__|4||The threshold used to determine when ADIDNS records are injected for the combo attack. Inveigh will track identical LLMNR and NBNS requests received from multiple systems. DNS records will be injected once the system count for identical LLMNR and NBNS requests exceeds the threshold.|
|__ADIDNSTTL__|600||DNS TTL in seconds for added A records.|
|__ADIDNSZone__|||The ADIDNS zone.|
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

### HTTP/HTTPS/Proxy Related

|Parameter|Default|Valid Values|Description
|:-----------|:-----------|:-----------|:--------------------------------|
|__Challenge__|||16 character hex NTLM challenge for use with the HTTP listener. If left blank, a random challenge will be generated for each request. This will only be used for non-relay captures.|
|__HTTP__|Y|Y/N|Enable/Disable HTTP challenge/response capture.|
|__HTTPAuth__|NTLM|Anonymous, Basic, NTLM, NTLMNoESS|HTTP/HTTPS server authentication type. This setting does not apply to wpad.dat requests. NTLMNoESS turns off the 'Extended Session Security' flag during negotiation.|
|__HTTPDirectory__|||Full directory path to enable hosting of basic content through the HTTP/HTTPS listener.|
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
|__FileUnique__|Y|Y/N|Enable/Disable outputting challenge/response hashes for only unique IP, domain/hostname, and username combinations when real time file output is enabled.|
|__Pcap__|N|Y/N|Enable/Disable dumping TCP/UDP packets to a pcap file or memory.|
|__PcapPortsTCP__|139, 445||Comma separated list of TCP ports to filter which packets will be written to the pcap file. Use 'All' to capture on all ports.|
|__PcapPortsUDP__|||Comma separated list of UDP ports to filter which packets will be written to the pcap file. Use 'All' to capture on all ports.|

## Miscellaneous  

|Parameter|Default|Valid Values|Description
|:-----------|:-----------|:-----------|:--------------------------------|
|__Elevated__|Y|Y/N|Set the privilege mode. Auto will determine if Inveigh is running with elevated privilege. If so, options that require elevated privilege can be used.|
|__Inspect__|||Switch to disable LLMNR, NBNS, HTTP, and SMB in order to only inspect LLMNR/NBNS traffic. 
|__IP__|||Local IP address for listening and packet sniffing. This IP address will also be used for LLMNR/mDNS/NBNS spoofing if the SpooferIP parameter is not set.|
|__MachineAccounts__|N|Y/N|Enable/Disable showing NTLM challenge/response captures from machine accounts.   
|__SMB__|Y|Y/N|Enable/Disable SMB challenge/response capture. Warning, LLMNR/NBNS spoofing can still direct targets to the host system's SMB server. Block TCP ports 445/139 or kill the SMB services if you need to prevent login requests from being processed by the Inveigh host.|
|__RunCount__|||Number of NTLMv1/NTLMv2 captures to perform before auto-exiting.|
|__RunTime__|||Run time duration in minutes.|