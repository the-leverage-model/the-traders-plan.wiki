DNS for thetradersplan.com is managed with CloudFlare.

# Overview

TTP's CloudFlare nameservers are:

* alec.ns.cloudflare.com
* lorna.ns.cloudflare.com

There are a number of records in DNS that were used for functions of the old cPanel environment in HostGator where thetradersplan.com was previously hosted:

* autoconfig (A)
* autodiscover (A)
* cpcalendars (A)
* cpcontacts (A)
* mail (A)
* webdisk (A)
* **whm (A) - This one should probably be left alone, as thetradersplan.com may be the hostname for Steven's HostGator server and thus this subdomain would be the primary access point for WHM. Need to investigate this.**
* cpanel (CNAME)
* ftp (CNAME)
* webmail (CNAME)
* _autodiscover._tcp (SRV)
* _caldavs._tcp (SRV and TXT)
* _caldav._tcp (SRV and TXT)
* _carddavs._tcp (SRV and TXT)
* _carddav._tcp (SRV and TXT)

These records can be removed but each should be tested to verify that they are indeed unneeded.