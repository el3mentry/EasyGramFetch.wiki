You would need a Domain Registrar and delete old nameservers.

Use default nameservers. Add DNS records according to what is given in the new server custom domain procedure. 

Wait for a few minutes before verifying.
Now in the new host, connect the imported domain to the virtual machine by creating the DNS records and also applying the given ‘nameserver’ urls to the domain register settings. Wait at least a few hours for the settings to apply.

https://learn.microsoft.com/en-us/azure/dns/dns-delegate-domain-azure-dns
https://learn.microsoft.com/en-us/azure/virtual-machines/custom-domain
[ Delegation of DNS Zones : https://learn.microsoft.com/en-us/azure/dns/dns-domain-delegation ]

Add A name record in the DNS setting of your server provider. [update nameservers on domain registrar, now nameserver is getting redirected to server provider (azure/digital ocean), now point the domain from to an IP address using A name record which will added in the server provider DNS settings]
