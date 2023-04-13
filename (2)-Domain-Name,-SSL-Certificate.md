Your server must be able to process two types of HTTPS requests: Verification Requests & Event Notifications. Since both requests use HTTPs, your server must have a valid TLS or SSL certificate correctly configured and installed. Self-signed certificates are not supported.

Github Student Pack also provides with a free Domain name valid for 1 year along with SSL certificates which is valid for the same duration.

Register the Domain name and generate the SSL certificate for the domain name.

## Point the domain to the VM

**Host your domain in Azure DNS:**

https://learn.microsoft.com/en-us/azure/dns/dns-delegate-domain-azure-dns

**Add Custom Domain to Azure VM:**

https://learn.microsoft.com/en-us/azure/virtual-machines/custom-domain

Make sure to create A records in the Azure DNS Zone. An A record maps a domain to the physical IP address of the computer hosting that domain and the Internet traffic uses the A record to find the computer hosting your domain's DNS settings.

Wait at least a few hours for the settings to apply.

***

If you are confused regarding DNS, **Delegation of DNS Zones** : [ https://learn.microsoft.com/en-us/azure/dns/dns-domain-delegation ](https://learn.microsoft.com/en-us/azure/dns/dns-domain-delegation)