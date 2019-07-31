# Overview
inWebo is a SaaS authentication provider. This document will explain how to use Gluu's inWebo interception script to configure the Gluu Server for authentication using inWebo’s browser authenticator called Virtual authenticator or inWebo’s desktop and mobile app called Authenticator 6.
In order to use this authentication mechanism your organization will need an inwebo account (Service ID) and users will need to download the inwebo mobile app.
# Prerequisites
1. A Gluu Server ([installation instructions](https://gluu.org/docs/ce/3.1.6/installation-guide/));
2. [inWebo installation script](https://github.com/GluuFederation/oxAuth/blob/version_3.1.6/Server/integrations/inwebo/inwebo.py) (included in the default Gluu Server distribution);
3. An account (Service ID) with inWebo.

# To Configure inWebo Account
1.	Create an inWebo account.
2.	Download certificates for API access
For detailed information on the same, check [this article.](https://inwebo.atlassian.net/wiki/spaces/DOCS/pages/1690872/General+principle).

# Configure CE Chroot
1.	Prepare the inwebo credential file /etc/certs/inwebo_creds.json with CERT_PASSWORD which will contain the passphrase of the configured certificates. 
The format of the inwebo_creds.json file is - {"CERT_PASSWORD": "<password_in_plain_text>"}
2.	Download the certificate (needed to make calls to Inwebo’s API) from inwebo console. Place the certificate in /etc/certs/<Filename.p12>

# Configure oxTrust
Follow the steps below to configure the inWebo module in the oxTrust Admin GUI.
1.	Navigate to Configuration > Manage Custom Scripts.
2.	Click on the Person Authentication tab.
3.	Scroll down to the inWebo authentication script and configure the following parameters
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

