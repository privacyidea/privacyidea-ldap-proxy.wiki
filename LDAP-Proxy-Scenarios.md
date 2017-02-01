We are looking at different scenarios how the application is using LDAP and thus
talking to the LDAP proxy. The scenarios depend on the LDAP Request types used and 
either the user issues an LDAP request or a service account issues an LDAP request.

# Scenarios

We assume, that applications will also use a service account, e.g. to enumerate users or
to search user attributes in LDAP.

At first we are regarding these three sceanrios:

1. No Service Account, Only User-Binds, No Search
2. No Service Account, Only User-Bind and User-Search
3. Service Account, User-Binds and Service Search

## No Service Accout. Only User-Bind.

The application does not use any service account.
The user is authenticated by a bind request. The user usually logs in with a 
*username*, but the BIND request needs a DN.

Thus the application knows a mapping like 

   cn=*username*,ou=some_OU,dc=company,dc=com

Thus the web application will generate a DN from the username with a fixed configuration.

> **note:** This will not work, if users are located in different OUs or Containers (CN) around the LDAP.

> **note:** This scenario does not use any LDAP SEARCH Request.

### LDAP Proxy Behaviour

## No Service Account. User-Bind and User-Search

After the user binds to the LDAP, the application uses this connection 
to do a LDAPSearchRequest in the user context. Thus the application will usually only fetch
attributes of the user.

### LDAP Proxy Behaviour

## Service Account

### LDAP Proxy Behaviour