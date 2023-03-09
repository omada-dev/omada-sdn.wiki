**Omada help description version**: `5.9.9`

<!-- TOC -->

- [Omada DDNS service Parameters - Namecheap](#omada-ddns-service-parameters---namecheap)
- [Omada DDNS service example - Namecheap](#omada-ddns-service-example---namecheap)
  - [Namecheap DDNS - Update Subdomain](#namecheap-ddns---update-subdomain)
  - [Namecheap DDNS - Update Domain](#namecheap-ddns---update-domain)

<!-- /TOC -->

### Omada DDNS service Parameters - Namecheap

**TIP**: Namecheap *currently* works **only with IPv4**. **IPv6 is not supported**

- **Username**:
  - If you want to update domain, then use: `@`
  - If you want to update subdomain, then enter subdomain, as example `mysubdomain`
- **Password**: To get your password, login to namecheap and go to *Dynamic DNS Password = Domain List* >> *click Manage next to the domain* >> *Advanced DNS tab* >> *Dynamic DNS*. If it is not enabled, enable it to check the password.
- **Domain Name**: Enter the domain name provided by your service provider. Remote users can use the domain name to access your local network through WAN port.
- **Update Interval**: Select how often the WAN IP address is automatically updated.
- **Update URL**: `http://dynamicdns.park-your-domain.com/update?host=[USERNAME]&domain=[DOMAIN]&password=[PASSWORD]&ip=[IP]`


### Omada DDNS service example - [Namecheap](https://www.namecheap.com/)

1. **click "Create New Dynamic DNS Entry"** button and create *Custom* service provider:
   
   ![DDNS_-_Create_New_custom_Dynamic_DNS_Entry.jpg](../../assets/How_to_DDNS_custom/DDNS_-_Create_New_custom_Dynamic_DNS_Entry.jpg "Create New Dynamic DNS Entry")

2. **Enter your parameters for ddns service with namecheap**

   #### Namecheap DDNS - Update Subdomain

   - If you want to ***update your subdomain***, use your subdomain as Username. 
     
     Example: *yoursubdomain.yourdomain.ltd*:

     ![DDNS_-_Create_New_custom_Dynamic_DNS_Entry_-_Namecheap_Subdomain.jpg](../../assets/How_to_DDNS_custom/DDNS_-_Create_New_custom_Dynamic_DNS_Entry_-_Namecheap_Subdomain.jpg "Create New Dynamic DNS Entry Example - Namecheap with Subdomain")
  
   #### Namecheap DDNS - Update Domain
   
   - If you want to ***update your domain***, use `@` as Username.
     
     Example: *yourdomain.ltd*:

     ![DDNS_-_Create_New_custom_Dynamic_DNS_Entry_-_Namecheap_domain.jpg](../../assets/How_to_DDNS_custom/DDNS_-_Create_New_custom_Dynamic_DNS_Entry_-_Namecheap_domain.jpg "Create New Dynamic DNS Entry Example - Namecheap domain")

3. **Click "Create"**
   
   ![Create_Cancel_dark.jpg](../../assets/buttons/Create_Cancel_dark.jpg "Click 'Create' or 'Cancel'")
