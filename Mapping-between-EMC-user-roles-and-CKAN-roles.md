This page documents how the EMC system is mapping its user roles to the CKAN roles.


#### Role R1 - Anonymous user

This role is being mapped to the standard CKAN anonymous user.


#### Role R2 - Registered user

This role is being mapped to the standard CKAN registered user.

#### Role R3 - Organization member

This role is being mapped to the standard CKAN organization `member` role.


#### Role R4 - Metadata editor

This role is being mapped to a customized CKAN organization `editor` role. We have modified the standard role in order to disallow managing a dataset's visibility.

Might need to further modify the role, depending on the decision on whether public datasets shall be editable or not.


#### Role R5 - Metadata publisher

This role is being mapped to the standard CKAN organization `admin` role. By default this role already has a set of permissions which match the requirements.


#### Role R6 - NSIF reviewer

TBD - Implementation of the NSIF reviewer role may probably lean on the standard CKAN `editor` role for an organization with a fixed title (of `NSIF`).


#### Role R7 - CSI reviewer

TBD - Implementation of the CSI reviewer role may probably lean on the standard CKAN `editor` role for an organization with a fixed title (of `CSI`).


#### Role R8 - Portal content manager

TBD - We will need a less privileged role to be able to modify static sections of the site


#### Role R9 - System administrator

This role is being mapped to the standard CKAN sysadmin role.