## Overall Implementation status

- **Mostly implemented (:green_circle: + :yellow_circle: ): 82/84 = 98 %**

  - Implemented fully (:green_circle:):  82/84 = 98 %
  - Implemented partially (:yellow_circle:): 0/84 = 0 %
  - Not implemented (:red_circle:): 2/84 = 2 %

---

| Id | Description | Implementation status |
| -- | ----------- | ---------- |
| RF01 | View public metadata records. All users shall be allowed to view public metadata records on the EMC. | :green_circle: |
| RF02 | Search for existing metadata records or DCPR records by text. Text searches shall allow filtering of existing catalogue records by a number of their existing textual properties. This shall include: a) Title; b) Abstract; c) Unique Identifier (also referred to as record search). | :green_circle: |
| RF03 | Search for existing metadata records or DCPR records by temporal extent. This type of search shall receive a user-supplied start and end date and use it as a filter option to match with the temporal information present on existing catalogue records. The following types of temporal search shall be supported: a) Start and/or end date; b) Recently added records. | :green_circle: |
| RF04 | Search for existing metadata records or DCPR records by spatial extent. Spatial extent searches shall enable intersecting existing catalogue records’ own spatial extent with a user-supplied spatial query. This spatial query can take the form of one of the following:<br /><br />a) Arbitrary bounding box – User provides a rectangular area of interest by either drawing on an interactive map or providing a set of geographical coordinates;<br /><br />b) Known geometry – User selects one of the pre-existing spatial layers available in the system and then selects the feature to use as a spatial filter. The system shall feature at least the following spatial layers for filtering: National boundaries, Regional boundaries, Municipal boundaries;<br /><br />c) Proximity – User is able to select a point on an interactive map and draw a buffer area around that point, based on a proximity radius. The resulting circular geometry is used as the catalogue metadata spatial extent filter. | :green_circle: |
| RF05 | Search for existing metadata records or DCPR records by organization. | :green_circle: 
| RF06 | Search for existing metadata records by theme. The system shall support at least the following themes: a) SASDI theme; b) UN-GGIM fundamental data theme. | :green_circle: |
| RF07 | Search for existing metadata records or DCPR records by arbitrary keywords. | :green_circle: |
| RF08 | Combine several search filters in order to refine search operations. The system shall allow performing a logical addition of the search filters discussed on requirements RF02, RF03, RF04, RF05, RF06 and RF07 | :green_circle: |
| RF09 | Search results shall present, for each catalogue record that is part of the search result set, the following properties: a) Graphical thumbnail; b) Spatial bounding box; c) Title; d) Abstract; e) Relevant date; f) User interface control to access further metadata details about the record; g) User interface control to access underlying dataset, if available online | :green_circle: |
| RF10 | Create saved searches. Registered users shall be able to save search parameters in order to be able to reproduce a search query at a future date. | :green_circle: |
| RF11 | Delete owned saved searches. | :green_circle: |
| RF12 | Delete non-owned saved searches (admin role) | :green_circle: |
| RF13 | View and search both public and private metadata records in owned organization. Users that are members of an organization shall be able to view and search all metadata records that belong to the organization, regardless of their publication status. | :green_circle: |
| RF14 | View and search private metadata records in non-owned organization. (admin) | :green_circle: |
| RF15 | Self register on the system.<br /><br />Anonymous users (R1) shall be able to self-register on the EMC in order to become Registered users (R2). Once a user has been registered it can be made a member of existing organizations and be given an organization-specific role. Membership shall be granted by metadata publishers (R5) and system administrators (R9). | :green_circle: |
| RF16 | Manage own user profile.<br /><br />Users that are granted a privileged role (R4, R5, R6, R7) must provide affiliation details on their user profile. These details shall characterize the user’s professional title and main job occupation within their respective organizations. | :green_circle: |
| RF17 | Manage non-owned user profile.<br /><br />A user’s profile shall only be modifiable by the user or by the system administrator. | :green_circle: |
| RF18 | Report errors with a metadata record or its underlying datasets.<br /><br />When a fault in a metadata record or in the underlying dataset(s) is detected, any user shall be able to notify the responsible party for the metadata record in order to inform him of the problem. This shall be done by means of submission of an electronic form that complies with Form D. | :green_circle: |
| RF19 | View simple system usage statistics<br /><br />All users of the system shall be able to visualize simple usage statistics in the portal. | :green_circle: |
| RF20 | View granular statistics on system usage and data | :red_circle: |
| RF21 | Generate reports about system data | :red_circle: |
| RF22 | Create dataset metadata record in owned organization.<br /><br />Metadata records shall conform to the SANS 1878 standard, which is also based on ISO19115 and ISO 19139.<br /><br />When created by user role Metadata Editor (R4), datasets shall always be created with a private status, so that they do not become published until a user with Metadata Publisher (R6) role approves them. | :green_circle: |
| RF23 | Create dataset metadata record interactively via the system UI.<br /><br />Metadata records created as specified in RF22. | :green_circle: |
| RF24 | Create dataset metadata record programatically via the system API.<br /><br />Metadata records created as specified in RF22. | :green_circle: |
| RF25 | Create dataset metadata record programatically by means of performing harvesting on remote metadata catalogues.<br /><br />Harvesting support shall be able to extract records from the following remote services:<br /><br/>- CKAN service<br />- Generic CSW service<br />- ~~ESRI ArcCatalog service~~<br />- ~~DataCITE service (in order to preserve compatibility with the previous EMC system)~~<br /><br />Metadata records created as specified in RF22. | :green_circle: |
| RF26 | Perform bulk import of metadata records via the system CLI. | :green_circle: |
| RF27 | Edit owned dataset metadata record | :green_circle: |
| RF28 | Edit dataset metadata record interactively via the system UI | :green_circle: |
| RF29 | Edit dataset metadata record via the system API. | :green_circle: |
| RF30 | Delete owned dataset metadata record that is private. | :green_circle: |
| RF31 | Delete owned dataset metadata record that has been published. (publisher and admin) | :green_circle: |
| RF32 | Publish owned dataset metadata record.<br /><br />Publishing a metadata record corresponds to making it visible to anonymous users (R1) (publisher, admin) | :green_circle: |
| RF33 | Create dataset in non-owned organization. (role R9) | :green_circle: |
| RF34 | Edit non-owned dataset. (role R9) | :green_circle: |
| RF35 | Delete non-owned dataset. (role R9) | :green_circle: |
| RF36 | Publish non-owned dataset. (role R9) | :green_circle: |
| RF37 | Add harvester of remote source of metadata records (admin) | :green_circle: |
| RF38 | Delete existing harvester of remote source of metadata records (admin) | :green_circle: | 
| RF39 | Configure harvesting of remote source of metadata records. (admin) | :green_circle: |
| RF40 | Create a new organization on the system | :green_circle: |
| RF41 | Modify owned organization | :green_circle: |
| RF42 | Modify non-owned organization | :green_circle: |
| RF43 | Delete owned organization | :green_circle: |
| RF44 | Delete non-owned organization | :green_circle: |
| RF45 | Assign membership to owned organization | :green_circle: |
| RF46 | Modify role of owned organization member | :green_circle: |
| RF47 | Assign membership to non-owned organization | :green_circle: |
| RF48 | Revoke membership to owned organization | :green_circle: |
| RF49 | Revoke membership to non-owned organization | :green_circle: |
| RF50 | Manage role of owned organization member | :green_circle: |
| RF51 | Manage role of non-owned organization member | :green_circle: |
| RF52 | View and search moderated DCPR records. | :green_circle: |
| RF53 | View and search owned unsubmitted DCPR records.<br /><br />DCPR creators shall be able to view and search for their own records regardless of their submission or moderation status. | :green_circle: |
| RF54 | Create DCPR record<br /><br />Registered users shall be allowed to create new DCPR records. After creation, these records shall be submitted for moderation, at which point they become public. | :green_circle: |
| RF55 | Create DCPR record with contents of Form E1 (see Annexure A). | :green_circle: |
| RF56 | Create DCPR record with contents of Form E2 (see Annexure B). | :green_circle: |
| RF57| Create DCPR record with contents of ~~Form F (see Annexure C)~~ Form D (Error reporting form). | :green_circle: |
| RF58 | Modify owned unsubmitted DCPR record | :green_circle: |
| RF59 | Delete owned unsubmitted DCPR record | :green_circle: |
| RF60 | Delete owned submitted DCPR record<br /><br />Once a DCPR record has been submitted for moderation it becomes immutable and cannot be deleted by any user role (except for the system administrator). | :green_circle: |
| RF61 | Submit owned DCPR record for approval | :green_circle: |
| RF62 | Add additional information to non-owned submitted DCPR record.<br /><br />During the DCPR revision and moderation workflow process, user roles that represent NSIF and CSI (R6, R7) shall be allowed to add additional notes to the relevant DCPR record. This shall be possible while the record has not been set to a terminal status. Once a record has been moderated, then it shall become immutable. | :green_circle: |
| RF63 | Moderate (approve/deny) submitted DCPR record.<br /><br />Moderation of a submitted DCPR record shall be the exclusive responsibility of the CSI representative user role (R7). | :green_circle: |
| RF64 | Modify previously moderated DCPR record.<br /><br />DCPR records that have been moderated become immutable, i.e. cannot be modified anymore (not even by the system administrator). | :green_circle: |
| RF65 | Delete moderated DCPR record<br /><br />DCPR records that have been moderated are immutable and cannot be deleted (except for the system administrator). This operation shall leave an audit trail on the system. | :green_circle: |
| RF66 | View and search non-owned and unsubmitted DCPR records<br /><br />DCPR records that have not been submitted for moderation are private and can only be searched and viewed by their creator (and the system administrator). | :green_circle: |
| RF67 | Modify non-owned unsubmitted DCPR record<br /><br />DCPR records that have not been submitted for moderation are private and can only be edited by their creator (or by the system administrator). | :green_circle: |
| RF68 | Delete non-owned unsubmitted DCPR record<br /><br />DCPR records that have not been submitted for moderation are private and can only be deleted by their creator (or by the system administrator). | :green_circle: |
| RF69 | Delete non-owned submitted DCPR record<br /><br />Submitted DCPR records cannot be deleted by normal users | :green_circle: |
| RF70 | Submit non-owned DCPR record for moderation<br /><br />A DCPR record can only be submitted for moderation by its creator or by the system administrator | :green_circle: |
| RF71 | Receive system notifications.<br /><br />Registered users shall be sent relevant system notifications, in accordance with their preference. Notifications shall be sent to user’s email address. | :green_circle: |
| RF72 | Configure system notifications.<br /><br />Registered users shall be able to enable/disable the various automated system notifications described in the requirements below. | :green_circle: |
| RF73 | Be notified of the creation of new metadata records, according to a set of filtering criteria.<br /><br />Metadata records shall always be owned by an organization. As such metadata notifications about actions performed on datasets that are not public shall apply only to users that are members of the relevant organization. | :green_circle: |
| RF74 | Be notified of the publication of new metadata records according to a set of filtering criteria. | :green_circle: |
| RF75 | Be notified of the publication of new DCPR records according to a set of filtering criteria. | :green_circle: |
| RF76 | Be notified about status changes in an owned submitted DCPR request. | :green_circle: |
| RF77 | Be notified about pending DCPR records that need review or moderation. | :green_circle: |
| RF78 | View and search the online Documentation section | :green_circle: |
| RF79 | View and search the Frequently Asked Questions section | :green_circle: |
| RF80 | Create tickets on the system helpdesk | :green_circle: |
| RF81 | Edit the Documentation section | :green_circle: |
| RF82 | Edit the Frequently Asked Questions section | :green_circle: |
| RF83 | View other public sections of the portal | :green_circle: |
| RF84 | Edit other public sections of the portal | :green_circle: |