This page documents how the EMC system is mapping its user roles to the CKAN roles.

| EMC system role | CKAN role | Notes |
| --------------- | --------- | ----- |
| R1 - Anonymous user | `anonymous user` | No customization needed
| R2 - registered user | `registered user` | No customization needed
| R3 - Organization member | `organization member` | No customization needed
| R4 - Metadata editor | `organization editor` | We have modified the standard role in order to disallow managing a dataset's visibility.<br /><br />Related issues: [#12](https://github.com/kartoza/ckanext-dalrrd-emc-dcpr/issues/12)<br /><br /> We might need to further modify the role, depending on the decision on whether public datasets shall be editable or not.
| R5 - Metadata publisher | `organization admin` | No customization needed
| R6 - NSIF reviewer | `organization member` | Implementation of the NSIF reviewer role has been implemented by leveraging the standard CKAN `organization member` role for an organization with a fixed title (of `NSIF`).
| R7 - CSI reviewer | `organization member` | Implementation of the CSI reviewer role has been implemented by leveraging the standard CKAN `organization editor` role for an organization with a fixed title (of `CSI`).
| R8 - Portal content manager | TBD | We will need a less privileged role to be able to modify static sections of the site
| R9 - System administrator | `sysadmin` | No customization needed


