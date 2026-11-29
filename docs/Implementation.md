## Implementation Guide ##

Create the private CA to be used by the lab.

run the command 
	"mkcert -cert-file lab.crt -key-file lab.key "midpoint.iam" "keycloak.iam" "jenkins.iam" "api.iam""


Add the domains to the /etc/hosts file

127.0.0.1       keycloak.iam midpoint.iam jenkins.iam api.iam

On already configured nginx proxy manager, import the .crt and .key files to create certificate. use this certificate to set up the domain for the
services and spin up the compose docker file.

copy the  the CSV file into /opt/midpoint/var/export/name_of_file.csv
navigate to https://midpoint.iam to access the IGA and import the CSV authoritative file



### Keycloak setup ###
in midpoint, you need to set up the Keycloak connector which is not natively shipped with midpoint.

go to "https://github.com/openstandia/connector-keycloak/releases" and download the .jar file

copy the downloaded .jar file into /var/lib/docker/volumes/iga_midpoint_home/_data/icf-connectors

for the Self-Signed certtificate, import it to midpoint to trust it with this command


sudo keytool -importcert -alias mkcert-root-ca \
  -file "$(mkcert -CAROOT)/rootCA.pem" \
  -keystore /var/lib/docker/volumes/enterprise_identity_management_platform_midpoint_home/_data/keystore.jceks \
  -storepass changeit \
  -storetype JCEKS


NOTE: Before you can connect the file, you need to first point  the file in the midpoint contianer. copy the HR.csv to midpoint path with command 
	docker cp HR.csv midpoint:/opt/midpoint/var/export/HR.csv
navigate to midpoint -> resources -> new resources and fill with the following info to connect the HR.csv file
change the file path to absolute and point the HR.csv file path by inputing /opt/midpoint/var/export/HR.csv


## After creation, navigate to resources -> all resources -> select the created inbound resources -> go to schema handling tab and configure it. 
	This is where midpoint map the inbound attributes and defined the inbound syncronisation logic##

Add Object Type:

    Click Add Object Type.

    Set DisplayName: EIMP Account Objecttype 

    Set Kind: account

    Set Intent: default

    Check Default: True
    
    Midpoint data type: User

	## Configure Attribute Inbound Mappings ##

NAME 						RESOURCE ATTRIBUTES				MIDPOINT PROPERTY

emp_mail					work_email					emailaddress
emp_manager_status				isManager					extension/isManager
emp_subunit					subunit						extension/subunit
emp_lastname					lastname					familyname
emp_firstname					firstname					givenName
emp_location					location					locality
emp_id						employee_id					name
emp_type					employee_type					subtype
emp_title					job_title					title				

### Synchronization ###

NAME 						SITUATION						ACTION

unmatched					unmatched						add focus
linked 						linked							synchronize
unlinked					unlinked						link

Now, click syncronization and defined what happened when new events are triggered
Under situation, select 'unmatched', under action, select 'add focus'. save and run. Check under users and new users should be populated.

##For some mapping in the Authoritative sources that doesnt have corresponding in midpoint, we will have to create an extension for them and map them##

Navigate to Schema -> New Schema -> from scratch and fill in the  fields. Create the items one by one. After saving, items should appear in attributes
mapping, preceeded with 'extension/'. Then, map them to the Authoritative corresponding attributes.

## create a baseline role for each department/subunit. Make sure th role name is the exact value of subunit from the CSV##

click role -> New role -> ALL roles and fill in the fields. # Manager roles should also be created for each subunit. ##
## Now, we have to make sure users are automatically assigned these subunit roles based on the subunit they belong ##
Go to object template -> new object template -> click on edit and paste the xml file into the xml config.
## The configuration pull the subunit value from extension/subunint and add user to correspondign role of the subunit value ##
## We have to make this configuration apply to all users ##
NAvigate to Configuration -> system -> policies -> object policies -> create a new one with the following info
		type == user or UserType

		Object template reference == the object template you configured.

Save and recompute. ## check the users and the roles should be applied. ##


NOw, we set up the keycloak resources to conncect the users.

first navigate to https://keycloak.iam to access the keycloak, use the credentials defined in the yml file

Create a new realm with the name 'eimp'.

	


Create the midpoint client in this realm with the following:

	client ID 			->		midpoint (leave other fields blank)
	client authentocation		-> 		ON
	Direct access grants		-> 		checked (leave other options unchecked) save the client.
## Make sure the service account roles has the following permission and 'kc-admin-api' is added to the client scope ###
	manage-users, view-realm, and query-groups,query-users, view-users, manage-clients and manage-realm

BAck in midpoint resources, create new resources choosing keycloak connector and fill the following:

	keycloak server url 	->	https://keycloak.iam
	client ID		->	midpoint
	Client secret		->	
	realm name		-> 	eimp
	target realm name	->	eimp

Create an account objecttype and outbound mapping

NAME 						MIDPOINT PROPERTY				RESOURCE ATTRIBUTES

emp_mail					emailaddress					email
emp_id						name						username
emp_lastname					familyname					lastname
emp_firstname					givenName					firstname

 ### In the attributes definition under the xml file, after the last mapping but before the credetials or activation paste the below block into it ###

 	    <attribute>
                <ref>ri:groups</ref>
                <fetchStrategy>explicit</fetchStrategy>
            </attribute>


Also set up the credential for midpoint to autogenerate password for the user to be passdown to keycloak


NAvigate to AD resources, under the account objecttype in schemahandling, select credentials, configure the outbound setting

	strenght -> Weak
	Expression -> Generate -> Mode -> Policy -> Value -> default Security Policy
Save and provisioned users in AD will automatically generated with password.
## After provisioning into keycloak, the account could be disable, to make sure it is auto enabled ##
NAvigate to AD resources, under the account objecttype in schemahandling, select Activation, configure the outbound setting for Administrative status
• Source: activation/administrativeStatus (or activation/effectiveStatus)
• Target: activation/administrativeStatus
• Strength: Strong (or Normal)

## Before provisioning, create correspoding group in keycloak for all midpoint roles you want provisioned ##

## To Provision the entitlement, we need these three things:

1. AD Group object type
        ↓
2. AD Account ↔ Group association
        ↓
3. Role inducement that gives users group membership ##

## To create the group objecttype:
NAvigate to the resources -> AD resources -> scheemahandling -> objecttype -> create new with the following:

	Kind 				->			Entitlement
	intent				->			group
	default 			->			false
	objectclass			->			group
	midpointdata-type		->			role

## To create the group Association:

 ## sometimes, you might to first declared the how the assocaition be configured if your midpoint version does not natively supports assocaition ##
 Go to schemahandling -> associationtype -> create new -> and fill with the following details:

Field								Value

Enabled								True
Name								Association for group management Keycloak
Direction							Subject to object
Explicit referential integrity					Leave Undefined

Under Subject:

Primary binding attribute					ri:groups
Secondary binding attribute					Leave empty
Local item name							ri:group

Under Object:

Primary binding attribute					groupId
Secondary binding attribute					Leave empty
Local item name							Leave empty

#Expand Delineation under both Subject and Object.

Subject delineation						Object class: user

Object delineation						Object class: group
   

NAvigate to the resources -> AD resources -> scheemahandling -> Association types -> create new with the following:
	name				->			group
	display name			->			Entitlement Association
	subject				->			Resource Account Objecttype
	object				->			Resource Entitlement Objecttype
	reference attribute		->			group
Navigate to mapping under this association type an set it to
name			-> 	group_association_mapping
expression		->	association from link
to Resource attribute	->	group
Save and exit the resource.

## To Provision the user into keycloak ##
Click the role(HR) -> inducement -> resources -> new :
Application resources 	->	EIMP Keycloak
Resource objecttype	->	Account objecttype
Grant Entitlement	->	HR
Save and recompute.
 ### Manager Roles ###
 Create the individual manager role in midpoint and keycloak. 
go to Resipositoty object -> system configuration. And enable autoassign by addinng this block

	<roleManagement>
            <autoassignEnabled>true</autoassignEnabled>
        </roleManagement>


## Now go to each Manager role and edit them ##

Navigate the manager role and add the (manager-role-provisioning.xml) to the xml.

In the specific role, click inducement -> resources -> create new resources -> select AD resource -> select resource account objecttype as resource
objecttype -> select the group you want user in this role to be entitled to in AD -> Leave the mapping as that already done in objecttype. 
Save and Recompute.

## Configuring Keycloak Downstreams ##
######## Jenkins ###########

Navigate to midpoint realm, create new client with openid and fill the fields:

Root URL				->		https://jenkins.iam
Home URL				->		https://jenkins.iam
Valid redirect URIs			->		https://jenkins.iam/securityRealm/finishLogin
Valid post logout redirect URIs		->		https://jenkins.iam/OicLogout
Web origins				->		https://jenkins.iam

 ## To make Jenkins actually receive the groups list (a scope that will be needed): ##
In Keycloak (eimp realm), open client scopes -> create client scope.
name = groups. click mapper -> select add mapper -> by configuration -> Group membership.
Set Name to groups and Token Claim Name to groups.
Turn Full group path OFF (otherwise Keycloak prefixes every group with a slash like /admins instead of admins).
Ensure Add to ID token and Add to userinfo are both ON save it
Click on the jenkins client -> Client scope -> add client scope -> select groups and add it.
Set Name to groups and Token Claim Name to groups.
Turn Full group path OFF (otherwise Keycloak prefixes every group with a slash like /admins instead of admins).
Ensure Add to ID token and Add to userinfo are both ON

Login to jenkins -> setting -> security -> change the Security Realm dropdown to 'Login with OpenID' and fill the fields:

Configuration mode				->			Discovery via well-known enpoint
Well-known configuration endpoint		->			https://keycloak.iam/realms/eimp/.well-known/openid-configuration
Advance-ovveride scopes				->			email profile openid groups
Userfields:
User name field name				->			preferred_username
Full name field name				->			name
Email field name				->			email
Groups field name				->			groups

Navigate to Manage and Assign Users, create the roles and assign the correspoding groups to each roles. save and recompute.

##### Nextcloud ####### (in case of lockout, use https://api.aim//login?direct=1)

Log into Nextcloud as your local admin user.
Click your profile icon in the top-right corner and select Apps.
Click the search icon (magnifying glass), type SSO & SAML authentication, and click Download and enable (enter your admin password if prompted).
Once enabled, click your profile icon again → Administration settings → scroll down the left sidebar and click SSO & SAML authentication.
Click Use built-in SAML authentication to open the configuration form.

Turn on Allow the use of multiple user back-ends (e.g. LDAP) and Use normal NextCloud Login Form


Attribute to map uid TO							uid
X.509 cert / private key					blank for now
Service Provider Entity ID					nextcloud (The Entity ID must exactly match the Client ID in Keycloak)
Identifier of the IdP entity					https://keycloak.iam/realms/eimp
URL Target of the IdP where SP will send authentication request message				https://<kc>/realms/<realm>/protocol/saml
SLO Request URL							https://keycloak.iam/realms/eimp/protocol/saml
SLO Response URL						https://keycloak.iam/realms/eimp/protocol/saml
Public X.509 certificate of the IdP	Keycloak → Realm settings → Keys → RS256 row → Certificate button. Paste the base64 text.
 ########## Attribute mapping ########
displayname							displayName
email								email
groups								groups 

Leave the rest blank. ( All these details can be find by navigating to Realm settings → General → Endpoints → SAML 2.0 Identity Provider Metadata.)

## Download the metadata.xml file and navigate back to keycloak and import the metadata as client. some of the fields will be auto filled while the rest
will be filled manually following the below configuration. Incase of clash, the imported filled fields take precedent over the below configs.##

clientID 			->				nextcloud
Root URL			->				https://api.aim
Valid redirect URIs		->				https://api.aim/apps/user_saml/saml/*
Master SAML Processing URL	->				https://api.aim/apps/user_saml/saml/acs
Save.
Name ID format: username	->				username
Force Post binding		->				ON
Sign documents	 		->				ON
Sign assertions			->				ON
Client signature required	->				OFF (turn this off for an easier demo setup)

####### Add Attribute Mappers in Keycloak ############
Go to the Client scopes tab inside nextcloud and click the dedicated scope. Click Add mapper → By configuration → User Property and add these:

Mapper type			->				User Property
Name				->				username
Property			->				Username
SAML Attribute Name		->				uid
SAML Attribute NameFormat 	->				Basic

Mapper type			->				User Property
Name				->				email
Property			->				email
SAML Attribute Name		->				email
SAML Attribute NameFormat 	->				Basic

Mapper type			->				User Property
Name				->				Display Name
Property			->				firsname
SAML Attribute Name		->				displayName
SAML Attribute NameFormat 	->				Basic


Click Add mapper → By configuration → Group list:
Mapper type			->				Group List
Name				->				groups
Group attribute name		->				groups
Full group path			->				OFF
SAML Attribute NameFormat 	->				Basic

## To avoid duplicacy ##
Navigate to the nextcloud client -> client scope and remove the role_client scope. Navigate back to nextcloud-dedicated under client scope and add the
role_list mapper: click add mapper by configuration -> role list:

Mapper type 							Role list
Name 								role_list
Role attribute name						Role
SAML Attribute NameFormat 					Basic
Single Role Attribute 						ON

Save and test the users.

## In nextcloud, under the files, create folders matching the appropriate files permission under this folder to the groups imported from keycloak
   Due to constraint of having to first login before the group can be imported, we can just create this correspoding groups in nextcloud. ##
## BAck in midpoint, create SoD policies for those groups ##

Go to the role -> assignment -> policy rule ->  create  a new policy rule -> give it a name -> go to policy constraint -> add exclusion ->
		under the exclusion section -> find Targetreference and select the role you want to conflict -> scroll down to policy action ->
		select approval. save (Same thing could be done to set up Enforcement SoD, just that in policyAction, enforcement will be selected)

## Simulate mover and leaver ##

A user from IT subunit was moved to Finance in the CSV. When I restart the midpoint, container, all access to induced from the IT role were revoked
and user was added to the finance role while inducing roles configured under the finance role. when I login in to one of the downstream app,
the user has been added to the Finance dept folder ACL.
			## Access Certification ##
# For testing purpose, all users whose dept == Account will be reviewed #
# And were not just going to review their access in the account role but all assignment of the users in the account role #
Go to Certification -> new campaign definition ->
Get the Account role OID and create a campaign certification Definition  with it and the following details

07f5eab7-6d1d-4526-b937-dd6e427e6684

Setting				Value

Name			Finance Department Access Certification
Object type		User
Objecttype filter	assignment/targetRef matches (oid = "07f5eab7-6d1d-4526-b937-dd6e427e6684")
Reviewer		Administrator for the first lab run
Remediation		Manual/report-only for the initial test
Stage duration		7 days

Go to the created campaign definition and start the campiagn -> check active campaign to make decision concerning the campaign.
start remediation to effect changes made.





