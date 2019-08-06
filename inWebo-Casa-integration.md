# Configuring Gluu for self-service 2FA with Casa and inWebo

## Overview
As an identity provider (IDP), the Gluu Server supports a wide range of standard two-factor authentication (2FA) mechanisms such as OTP, FIDO, and browser certificates. Gluu can also be configured to support authentication products from commercial vendors like [inWebo](https://inwebo.com), a provider of multi-factor authentication (MFA) solutions for web, mobile, and non-web applications like RADIUS, VPN, and Wi-Fi.

In this tutorial, we'll explain how to configure the [Gluu Server](https://gluu.org) for 2FA using inWebo’s browser-based authentication mechanism, called Virtual Authenticator, and inWebo’s desktop and mobile app, called Authenticator 6. We'll also demonstrate how to setup [Casa](https://casa.gluu.org), a self-service portal for the Gluu Server, so end-user's can manage their own inWebo credentials from within the IDP's domain, i.e. no redirect to, or account at inWebo is necessary for end-users to manage their 2FA credentials, thus providing a more consistent user experience.  

## Prerequisites
For this tutorial, you'll need the following: 

1. Gluu Server 3.1.6 -- ([Installation instructions](https://gluu.org/docs/ce/3.1.6/installation-guide/))    
1. Casa 3.1.6 -- ([Installation instructions](https://gluu.org/docs/casa/3.1.6)) 
1. The [inWebo installation script](https://github.com/GluuFederation/oxAuth/blob/version_3.1.6/Server/integrations/inwebo/inwebo.py), which is included in the default Gluu Server distribution    
1. An account (Service ID) with inWebo   
1. A smartphone with the inWebo mobile app installed  

## Configure inWebo Account     
1. Create an inWebo account      
1. Download certificates for API access. Read [this article](https://inwebo.atlassian.net/wiki/spaces/DOCS/pages/1690872/General+principle) for more details     

## Configure Gluu Server chroot
1. Prepare the inwebo credential file `/etc/certs/inwebo_creds.json` with `CERT_PASSWORD` which will contain the passphrase of the configured certificates. The format of the `inwebo_creds.json` file is - `{"CERT_PASSWORD": "<password_in_plain_text>"} `     
1. Download the certificate from the inWebo console, which is needed to make calls to inWebo’s API. Place the certificate in `/etc/certs/<Filename.p12>`      

## Configure oxTrust
There are two steps to complete from within oxTrust:

1. [Enable the inWebo authentication mechanism](#enable-inwebo)
1. [Make inWebo authentication default](#make-inwebo-the-default)  

### Enable inWebo
Follow the steps below to configure inWebo authentication via the oxTrust Admin GUI.

1. Navigate to `Configuration` > `Manage Custom Scripts`    
1. Click on the Person Authentication tab      
1. Scroll down to the inWebo authentication script and configure the following parameters

    
    <table>
    <th>Property name</th><th>Property value</th>
    <tr><td>iw_cert_store_type</td><td>pkcs12</tr>
    <tr><td>iw_cert_path</td><td>/etc/certs/Filename.p12</td></tr>
    <tr><td>iw_creds_file</td><td>/etc/certs/iw_creds.json</td></tr>
    <tr><td>iw_service_id</td><td>1234</td></tr>
    <tr><td>iw_api_uri</td><td>https://api.myinwebo.com/FS?</td></tr>
    <tr><td>iw_push_withoutpin</td><td>false</td></tr>
    <tr><td>2fa_requisite</td><td>false</td></tr>
    </table>
    

1.	Enable the script by ticking the check box "Enabled"
 
Now, inWebo is an available authentication mechanism for your Gluu Server. This means that, using OpenID Connect `acr_values`, applications can now request inWebo authentication for their users. For the purpose of this tutorial, next we'll make inWebo the default authentication mechanism.  

### Make inWebo the Default 

To make inWebo authentication the default mechanism for apps leveraging your Gluu Server, follow these instructions: 

1.	Navigate to `Configuration` > `Manage Authentication` 
1.	Select the `Default Authentication Method` tab.  
1.	You'll see two options: `Default acr` and `oxTrust acr`. For the sake of this tutorial, simply change the `default_acr` field to inWebo. 

## Test 2FA

## Setup Casa

## Test Self-Service