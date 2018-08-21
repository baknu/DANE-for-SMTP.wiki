## Authoritative name server support (DANE publication)
### I. Supported:
- BIND
- NSD
- Knot
- Infoblox 
- Google domains
- Cloudflare?
- ...

### II. Requested:
- TBD

## Outbound mail server support (DANE verification)
### I. Supported:

- Postfix (since version 2.11.0, January 2014): http://www.postfix.org/TLS_README.html#client_tls_dane 
- Halon (since version 3.4-r2, November 2015): https://halon.io/dane and https://wiki.halon.io/DANE 
- OpenSSL (since version 1.1.0, August 2016): https://www.openssl.org/docs/manmaster/man3/SSL_CTX_dane_enable.html and https://www.openssl.org/docs/manmaster/man1/openssl-s_client.html 
- Cloudmark (since version 5.2, March 2017): https://blog.cloudmark.com/2017/03/27/dane-and-email-security/ 
- Exim (since version 4.91, April 2018 / experimental since version 4.85, January 2015.
): https://www.exim.org/exim-html-current/doc/html/spec_html/ch-encrypted_smtp_connections_using_tlsssl.html 
- Mail-in-a-Box (uses Postfix): https://github.com/mail-in-a-box/mailinabox/blob/master/security.md 
- ldns (uses OpenSSL): https://www.nlnetlabs.nl/documentation/ldns/dane_8h.html 
- MeTA1 (since about August 2016, with OpenSSL 1.1): http://www.meta1.org/ 
- PowerMTA (since version 5.0): https://twitter.com/Port25Solutions/status/1029770765716123648

### II. Requested:

- Cisco: Bug ID: CSCuo87918 - [ Feature Request] TLS DANE Support for Email Security Appliance, https://bst.cloudapps.cisco.com/bugsearch/bug/CSCuo87918/  
- MS O365: https://office365.uservoice.com/forums/273493-office-365-admin/suggestions/13415532-dnssec-support-in-office-365/ and https://office365.uservoice.com/forums/289138-office-365-security-compliance/suggestions/32360299-dnssec-support-in-office-365 
- Fortinet: https://fortinet.uservoice.com/forums/23797-fortipartner-feature-requests/suggestions/7029885-fortimail-dnssec-support 
- Protonmail: https://protonmail.uservoice.com/forums/284483-feedback/suggestions/34338826-implement-dane-for-added-security-and-privacy  and  https://protonmail.uservoice.com/forums/284483-feedback/suggestions/16593601-support-dane 


