# Configuring Gluu for 2FA with inWebo

## Overview
The Gluu Server supports a wide range of open standard authentication mechanisms and workflows, such as OTP, mobile push notifications, FIDO, browser certificates and more. In addition, Gluu supports authentication products from commercial vendors like inWebo, a provider of multi-factor authentication (MFA) solutions for web, mobile, and non-web applications like RADIUS, VPN, and Wi-Fi.

In this tutorial, we'll explain how to configure the Gluu Server for two-factor authentication (2FA) using inWebo’s browser-based authentication mechanism, called Virtual Authenticator, and inWebo’s desktop and mobile app, called Authenticator 6. We'll also demonstrate how to setup Casa, the Gluu Server's self-service portal, so end-user's can manage their own inWebo credentials. 

## Prerequisites
1. A Gluu Server -- ([Installation instructions](https://gluu.org/docs/ce/3.1.6/installation-guide/));
1. The [inWebo installation script](https://github.com/GluuFederation/oxAuth/blob/version_3.1.6/Server/integrations/inwebo/inwebo.py), which is included in the default Gluu Server distribution;
1. An account (Service ID) with inWebo.
1. The inwebo mobile app.

## Configure inWebo Account
1. Create an inWebo account.
1. Download certificates for API access. Read [this article](https://inwebo.atlassian.net/wiki/spaces/DOCS/pages/1690872/General+principle) for more details. 

## Configure Gluu Server Chroot
1. Prepare the inwebo credential file `/etc/certs/inwebo_creds.json` with `CERT_PASSWORD` which will contain the passphrase of the configured certificates. The format of the inwebo_creds.json file is - {"CERT_PASSWORD": "<password_in_plain_text>"}
1. Download the certificate (needed to make calls to inWebo’s API) from the inWebo console. Place the certificate in `/etc/certs/<Filename.p12>`

## Configure oxTrust
Follow the steps below to configure inWebo authentication via the oxTrust Admin GUI.
1. Navigate to `Configuration` > `Manage Custom Scripts`.
1. Click on the Person Authentication tab.
1. Scroll down to the inWebo authentication script and configure the following parameters
    ```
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
    ```

4.	Enable the script by ticking the check box "Enabled"
 
Now, inWebo is an available authentication mechanism for your Gluu Server. This means that, using OpenID Connect acr_values, applications can now request inWebo authentication for users.
<br/>Note:To make sure inWebo  has been enabled successfully, you can check your Gluu Server's OpenID Connect configuration by navigating to the following URL: https://your.hostname/.well-known/openid-configuration. Find "acr_values_supported": and you should see "inwebo".

# Make inWebo the Default Authentication Mechanism
Now applications can request inWebo authentication, but what if you want to make inWebo your default authentication mechanism? You can follow these instructions:
1.	Navigate to Configuration > Manage Authentication.
2.	Select the Default Authentication Method tab.
3.	In the Default Authentication Method window you will see two options: Default acr and oxTrust acr.
* The oxTrust acr field controls the authentication mechanism that is presented to access the oxTrust dashboard GUI (the application you are in).
* The Default acr field controls the default authentication mechanism that is presented to users from all applications that leverage your Gluu Server for authentication.

You can change one or both fields to inWebo authentication as you see fit. If you want inWebo to be the default authentication mechanism for access to oxTrust and all other applications that leverage your Gluu Server, change both fields to “inwebo”.

