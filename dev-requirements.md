# Development requirements

This page lists the the user roles and requirements that we are aiming to meet. they have been transcribed from internal docs in order to provide better visibility and ease development engagement. If something is not clear, please refer to the original requirements document, as it may contain additional detail.

- [System User Roles](wiki/system-user-roles)
- [General Requirements](wiki/general-requirements)
- [Functional Requirements](wiki/functional-requirements)
- [Non-functional Requirements](wiki/non-functional-requirements)


### [System User Roles](system-user-roles)

| Id | Name | Description | Tracked in |
| -- | ---- | ----------- | ---------- |
| R1 | Anonymous user | An anonymous user shall have search and viewing capabilities over public metadata records of the EMC. This user role is not required to register on the EMC. It is also not a member of any organization. The system will gather general data analytics about usage patterns, in a privacy-minded way. The system will not collect any personal data from anonymous users. This role is also able to search and view DCPR records which have already been moderated. | Does not require custom development - Provided by CKAN
| R2 | Registered user | This represents a general user, that has registered an identity on the system. Registering grants access to additional features over role R1, such as the ability to receive notifications or the ability to save searches. This actor is not a member of any organization. As such, it is only able to access catalogue records which are public. Catalogue record access is read-only, i.e. the user role is not able to create new metadata records, nor modify existing records in any way. Deleting metadata records is also not permitted. This role is also allowed to initiate DCPR workflows by creating and submitting requests. | Does not require custom development - Provided by CKAN
| R3 | Organization member | This represents a registered user that has been made a member of an organization. In addition to the same access permissions as described for role R2 it also has permission to view the organization’s metadata records that are not public. Note that a single user can be made a member of multiple organizations. | Does not require custom development - Provided by CKAN
| R4 | Metadata editor | This represents a privileged user, that is part of a known institution or company. This actor must register on the EMC and provide additional information about its affiliation.<br /><br />This role is a member of an organization (can be made member of multiple organizations, as required). It shall have permission to create, edit and delete metadata records on the EMC in the organizations where it is a member. However, it is not allowed publish metadata records in order to make them public. An organization can have multiple users with this role. The process by which multiple organization metadata editors coordinate their workflows is not being modelled inside the system. That is left as an external workflow.<br /><br />This actor is useful for modelling the interactions of internal department users, or of external vendors, which are likely to have the need to create metadata records on the EMC but might not necessarily have a responsibility for the metadata record’s final publication. It can also be used to model the role of a dataset custodian representative, as in a user nominated by a dataset custodian to perform metadata capturing duties. | [#12](https://github.com/kartoza/ckanext-dalrrd-emc-dcpr/issues/12)
| R5 | Metadata publisher | This represents a privileged user that is part of a known institution. It has the power to publish metadata records for consumption by the public. It also has permission to create, delete and edit metadata records that are owned by its organization.<br /><br />This actor is useful for modelling metadata custodians, which are users that have special responsibilities, as mandated by the Spatial Data Infrastructure Act, 2003. These are members of the institutions nominated by the CSI that have been appointed to manage collections of base datasets metadata records on the EMC. This actor is also useful to monitor general metadata publishers.<br /><br />Metadata publishers are also able to manage other users’ permissions to their datasets. This is done by granting registered users with membership to their respective organization(s) and by setting the relevant organization roles.<br /><br />There can be multiple users with this role within an organization. The process by which multiple metadata publishers of an organization coordinate their workflows is not being modelled inside the system – this coordination is kept outside of the system’s scope. | Mapped to the standard CKAN `organization admin` role - see [user-roles](Mapping-between-EMC-user-roles-and-CKAN-roles)
| R6 | NSIF reviewer | This user role represents a registered user that acts on behalf of the NSIF and it is involved in the DCPR and error reporting workflows. It is able to visualize unmoderated DCPR requests and add additional information to them. This information shall reflect the recommendation of the NSIF to the CSI on whether the relevant DCPR request seems adequate or not.
| R7 | CSI reviewer | This actor represents a registered user that acts on behalf of the CSI and is able to approve or deny DCPR requests. It is also involved in the error reporting workflow.
| R8 | Portal content manager | This actor represents a registered user that is allowed to manage extra content on the system, such as the documentation sections, recent news, additional static sections, etc.
| R9 | System administrator | A user role that possesses full access permissions, being able to configure and maintain all aspects of the EMC and the DCPR.



### [General Requirements](general-requirements)

| Id | Description | Tracked in |
| -- | ----------- | ---------- |
| RG01 | The EMC/DCPR system shall be available to any user that has an Internet connection and a web browser. The system shall be implemented with standard web technologies, not requiring end users to pre-install any proprietary software on their respective devices.
| RG02 | User interface design elements shall match official guidelines laid out by the GCIS, NSIF, DALRRD.
| RG03 | System shall implement a responsive User Interface (UI) that adapts to mobile platforms - target device form factors shall be: a) Entry level mobile phones and tablets; b) Consumer grade desktop computer workstations and laptops
| RG04 | System shall follow established UI paradigms in order to present a familiar and logical interaction and UX.
| RG05 | Portal must implement basic SEO techniques, such that it is promoted by Web search engines.
| RG06 | System shall accommodate metadata records for all official base datasets identified by CSI. SASDI’s priority and design focus is on metadata describing official base datasets. Although it will also store and manage metadata describing value-added and other non-base datasets, it is the responsibility of the owners of those metadata records to ensure they are populated correctly and sufficiently to meetany requirements beyond the scope of official base data metadata requirements, such as Intellectual Property (IP) (all base datasets are simply State Copyright), security classification, sensitivity, confidentiality or complex domains.
| RG07 | System shall accommodate metadata records for non-base datasets.
| RG08 | Portal must have useful documentation and other learning resources.
| RG09 | Actions taken on the portal shall be auditable. The system shall be able to track data editing operations and provide an audit trail that specifies which user performed the modification and on which date.

### [Functional Requirements](functional-requirements)

| Id | Description | Tracked in |
| -- | ----------- | ---------- |
| RF01 | View public metadata records. All users shall be allowed to view public metadata records on the EMC.
| RF02 | Search for existing metadata records or DCPR records by text. Text searches shall allow filtering of existing catalogue records by a number of their existing textual properties. This shall include: a) Title; b) Abstract; c) Unique Identifier (also referred to as record search).
| RF03 | Search for existing metadata records or DCPR records by temporal extent. This type of search shall receive a user-supplied start and end date and use it as a filter option to match with the temporal information present on existing catalogue records. The following types of temporal search shall be supported: a) Start and/or end date; b) Recently added records.
| RF04 | Search for existing metadata records or DCPR records by spatial extent. Spatial extent searches shall enable intersecting existing catalogue records’ own spatial extent with a user-supplied spatial query. This spatial query can take the form of one of the following:<br /><br />a) Arbitrary bounding box – User provides a rectangular area of interest by either drawing on an interactive map or providing a set of geographical coordinates;<br /><br />b) Known geometry – User selects one of the pre-existing spatial layers available in the system and then selects the feature to use as a spatial filter. The system shall feature at least the following spatial layers for filtering: National boundaries, Regional boundaries, Municipal boundaries;<br /><br />c) Proximity – User is able to select a point on an interactive map and draw a buffer area around that point, based on a proximity radius. The resulting circular geometry is used as the catalogue metadata spatial extent filter.
| RF05 | Search for existing metadata records or DCPR records by organization.
| RF06 | Search for existing metadata records by theme. The system shall support at least the following themes: a) SASDI theme; b) UN-GGIM fundamental data theme.
| RF07 | Search for existing metadata records or DCPR records by arbitrary keywords.
| RF08 | Combine several search filters in order to refine search operations. The system shall allow performing a logical addition of the search filters discussed on requirements RF02, RF03, RF04, RF05, RF06 and RF07
| RF09 | Search results shall present, for each catalogue record that is part of the search result set, the following properties: a) Graphical thumbnail; b) Spatial bounding box; c) Title; d) Abstract; e) Relevant date; f) User interface control to access further metadata details about the record; g) User interface control to access underlying dataset, if available online
| RF10 | Create saved searches. Registered users shall be able to save search parameters in order to be able to reproduce a search query at a future date.
| RF11 | Delete owned saved searches.
| RF12 | Delete non-owned saved searches (admin role)
| RF13 | View and search both public and private metadata records in owned organization. Users that are members of an organization shall be able to view and search all metadata records that belong to the organization, regardless of their publication status.
| RF14 | View and search private metadata records in non-owned organization. |
| RF15 | Self register on the system.<br /><br />Anonymous users (R1) shall be able to self-register on the EMC in order to become Registered users (R2). Once a user has been registered it can be made a member of existing organizations and be given an organization-specific role. Membership shall be granted by metadata publishers (R5) and system administrators (R9). |
| RF16 | Manage own user profile.<br /><br />Users that are granted a privileged role (R4, R5, R6, R7) must provide affiliation details on their user profile. These details shall characterize the user’s professional title and main job occupation within their respective organizations. |
| RF17 | Manage non-owned user profile.<br /><br />A user’s profile shall only be modifiable by the user or by the system administrator. |
| RF18 | Report errors with a metadata record or its underlying datasets.<br /><br />When a fault in a metadata record or in the underlying dataset(s) is detected, any user shall be able to notify the responsible party for the metadata record in order to inform him of the problem. This shall be done by means of submission of an electronic form that complies with Form D. |
| RF19 | View simple system usage statistics<br /><br />All users of the system shall be able to visualize simple usage statistics in the portal. |
| RF20 | View granular statistics on system usage and data |
| RF21 | Generate reports about system data |
| RF22 | Create dataset metadata record in owned organization.<br /><br />Metadata records shall conform to the SANS 1878 standard, which is also based on ISO19115 and ISO 19139.<br /><br />When created by user role Metadata Editor (R4), datasets shall always be created with a private status, so that they do not become published until a user with Metadata Publisher (R6) role approves them. |
| RF23 | Create dataset metadata record interactively via the system UI.<br /><br />Metadata records created as specified in RF19. |
| RF24 | Create dataset metadata record programatically via the system API.<br /><br />Metadata records created as specified in RF19.
| RF25 | Create dataset metadata record programatically by means of performing harvesting on remote metadata catalogues.<br /><br />Harvesting support shall be able to extract records from the following remote services:<br /><br/>- CKAN service<br />- Generic CSW service<br />- ESRI ArcCatalog service<br />-DataCITE service (in order to preserve compatibility with the previous EMC system)<br /><br />Metadata records created as specified in RF19.
| RF26 | Perform bulk import of metadata records via the system CLI. |
| RF27 | Edit owned dataset metadata record |
| RF28 | Edit dataset metadata record interactively via the system UI |
| RF29 | Edit dataset metadata record via the system API. |
| RF30 | Delete owned dataset metadata record that is private. |
| RF31 | Delete owned dataset metadata record that has been published. |
| RF32 | Publish owned dataset metadata record.<br /><br />Publishing a metadata record corresponds to making it visible to anonymous users (R1) |
| RF33 | Create dataset in non-owned organization. (role R9) |
| RF34 | Edit non-owned dataset. (role R9) |
| RF35 | Delete non-owned dataset. (role R9) |
| RF36 | Publish non-owned dataset. (role R9) |
| RF37 | Add harvester of remote source of metadata records |
| RF38 | Delete existing harvester of remote source of metadata records |
| RF39 | Configure harvesting of remote source of metadata records. |
| RF40 | Create a new organization on the system |
| RF41 | Modify owned organization |
| RF42 | Modify non-owned organization |
| RF43 | Delete owned organization |
| RF44 | Delete non-owned organization |
| RF45 | Assign membership to owned organization |
| RF46 | Modify role of owned organization member |
| RF47 | Assign membership to non-owned organization |
| RF48 | Revoke membership to owned organization |
| RF49 | Revoke membership to non-owned organization |
| RF50 | Manage role of owned organization member |
| RF51 | Manage role of non-owned organization member |
| RF52 | View and search moderated DCPR records. |
| RF53 | View and search owned unsubmitted DCPR records.<br /><br />DCPR creators shall be able to view and search for their own records regardless of their submission or moderation status. |
| RF54 | Create DCPR record<br /><br />Registered users shall be allowed to create new DCPR records. After creation, these records shall be submitted for moderation, at which point they become public. |
| RF55 | Create DCPR record with contents of Form E1 (see Annexure A). |
| RF56 | Create DCPR record with contents of Form E2 (see Annexure B). |
| RF57 | Create DCPR record with contents of Form F (see Annexure C). |
| RF58 | Modify owned unsubmitted DCPR record |
| RF59 | Delete owned unsubmitted DCPR record |
| RF60 | Delete owned submitted DCPR record<br /><br />Once a DCPR record has been submitted for moderation it becomes immutable and cannot be deleted by any user role (except for the system administrator). |
| RF61 | Submit owned DCPR record for approval |
| RF62 | Add additional information to non-owned submitted DCPR record.<br /><br />During the DCPR revision and moderation workflow process, user roles that represent NSIF and CSI (R6, R7) shall be allowed to add additional notes to the relevant DCPR record. This shall be possible while the record has not been set to a terminal status. Once a record has been moderated, then it shall become immutable. |
| RF63 | Moderate (approve/deny) submitted DCPR record.<br /><br />Moderation of a submitted DCPR record shall be the exclusive responsibility of the CSI representative user role (R7). |
| RF64 | Modify previously moderated DCPR record.<br /><br />DCPR records that have been moderated become immutable, i.e. cannot be modified anymore (not even by the system administrator).
| RF65 | Delete moderated DCPR record<br /><br />DCPR records that have been moderated are immutable and cannot be deleted (except for the system administrator). This operation shall leave an audit trail on the system. |
| RF66 | View and search non-owned and unsubmitted DCPR records<br /><br />DCPR records that have not been submitted for moderation are private and can only be searched and viewed by their creator (and the system administrator). |
| RF67 | Modify non-owned unsubmitted DCPR record<br /><br />DCPR records that have not been submitted for moderation are private and can only be edited by their creator (or by the system administrator). |
| RF68 | Delete non-owned unsubmitted DCPR record<br /><br />DCPR records that have not been submitted for moderation are private and can only be deleted by their creator (or by the system administrator). |
| RF69 | Delete non-owned submitted DCPR record<br /><br />Submitted DCPR records cannot be deleted by normal users |
| RF70 | Submit non-owned DCPR record for moderation<br /><br />A DCPR record can only be submitted for moderation by its creator or by the system administrator |
| RF71 | Receive system notifications.<br /><br />Registered users shall be sent relevant system notifications, in accordance with their preference. Notifications shall be sent to user’s email address. |
| RF72 | Configure system notifications.<br /><br />Registered users shall be able to enable/disable the various automated system notifications described in the requirements below. |
| RF73 | Be notified of the creation of new metadata records, according to a set of filtering criteria.<br /><br />Metadata records shall always be owned by an organization. As such metadata notifications about actions performed on datasets that are not public shall apply only to users that are members of the relevant organization. |
| RF74 | Be notified of the publication of new metadata records according to a set of filtering criteria. |
| RF75 | Be notified of the publication of new DCPR records according to a set of filtering criteria. |
| RF76 | Be notified about status changes in an owned submitted DCPR request. |
| RF77 | Be notified about pending DCPR records that need review or moderation. |
| RF78 | View and search the online Documentation section |
| RF79 | View and search the Frequently Asked Questions section |
| RF80 | Create tickets on the system helpdesk |
| RF81 | Edit the Documentation section |
| RF82 | Edit the Frequently Asked Questions section |
| RF83 | View other public sections of the portal |
| RF84 | Edit other public sections of the portal |


### [Non-Functional Requirements](non-functional-requirements)

| Id | Description | Tracked in |
| -- | ----------- | ---------- |
| RNF01 | System shall be as fault-tolerant as feasible. Main components of the system shall be deployed with a redundancy strategy spanning multiple physical nodes in order to avoid single points of failure. This needs to be planned according to the hardware made available for the project execution.
| RNF02 | System shall be implemented in a way to maximize availability. Availability target shall be of 24 * 365 hours – this project does not include an SLA contract though, so this is to be met on a best effort basis, according to the negotiated contract.
| RNF03 | Portal must load as quickly as possible. Target shall be to get a maximum page load time of 5 seconds on a standard laptop with a 10Mbps Internet connection.
| RNF04 | Portal shall be compatible with major web browsers released since 2019 – this includes desktop and mobile browsers.
| RNF05 | System must implement standard security measures in order to prevent malicious attacks. At the very least, it shall implement the following: a) Encrypt web traffic with Transport Layer Security (TLS); b) Will not expose databases, message queues and other internal services to the public Internet; c) Assign access controls to the system infrastructure according with the principle of least privilege, i.e. to not provide more privileges than absolutely necessary
| RNF06 | System must implement an automated backup strategy in order to prevent data loss. Moreover, backups shall be stored on a physically separated location.
| RNF07 | System recovery from a previous backup shall be implemented in a way to minimize downtime.