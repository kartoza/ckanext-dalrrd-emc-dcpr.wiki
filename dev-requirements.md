# Development requirements

This page lists the the user roles and requirements that we are aiming to meet. they have been transcribed from internal docs in order to provide better visibility and ease development engagement. If something is not clear, please refer to the original requirements document, as it may contain additional detail.

### [System User Roles](system-user-roles)

| Id | Name | Description | Tracked in |
| -- | ---- | ----------- | ---------- |
| [R1](#r1) | Anonymous user | An anonymous user shall have search and viewing capabilities over public metadata records of the EMC. This user role is not required to register on the EMC. It is also not a member of any organization. The system will gather general data analytics about usage patterns, in a privacy-minded way. The system will not collect any personal data from anonymous users. This role is also able to search and view DCPR records which have already been moderated.
| [R2](#r2) | Registered user | This represents a general user, that has registered an identity on the system. Registering grants access to additional features over role R1, such as the ability to receive notifications or the ability to save searches. This actor is not a member of any organization. As such, it is only able to access catalogue records which are public. Catalogue record access is read-only, i.e. the user role is not able to create new metadata records, nor modify existing records in any way. Deleting metadata records is also not permitted. This role is also allowed to initiate DCPR workflows by creating and submitting requests.
| [R3](#r3) | Organization member | This represents a registered user that has been made a member of an organization. In addition to the same access permissions as described for role R2 it also has permission to view the organization’s metadata records that are not public. Note that a single user can be made a member of multiple organizations.
| [R4](#r4) | Metadata editor | This represents a privileged user, that is part of a known institution or company. This actor must register on the EMC and provide additional information about its affiliation.<br /><br />This role is a member of an organization (can be made member of multiple organizations, as required). It shall have permission to create, edit and delete metadata records on the EMC in the organizations where it is a member. However, it is not allowed publish metadata records in order to make them public. An organization can have multiple users with this role. The process by which multiple organization metadata editors coordinate their workflows is not being modelled inside the system. That is left as an external workflow.<br /><br />This actor is useful for modelling the interactions of internal department users, or of external vendors, which are likely to have the need to create metadata records on the EMC but might not necessarily have a responsibility for the metadata record’s final publication. It can also be used to model the role of a dataset custodian representative, as in a user nominated by a dataset custodian to perform metadata capturing duties.
| [R5](#r5) | Metadata publisher | This represents a privileged user that is part of a known institution. It has the power to publish metadata records for consumption by the public. It also has permission to create, delete and edit metadata records that are owned by its organization.<br /><br />This actor is useful for modelling metadata custodians, which are users that have special responsibilities, as mandated by the Spatial Data Infrastructure Act, 2003. These are members of the institutions nominated by the CSI that have been appointed to manage collections of base datasets metadata records on the EMC. This actor is also useful to monitor general metadata publishers.<br /><br />Metadata publishers are also able to manage other users’ permissions to their datasets. This is done by granting registered users with membership to their respective organization(s) and by setting the relevant organization roles.<br /><br />There can be multiple users with this role within an organization. The process by which multiple metadata publishers of an organization coordinate their workflows is not being modelled inside the system – this coordination is kept outside of the system’s scope.
| <span id="r6">R6</a> | NSIF reviewer | This user role represents a registered user that acts on behalf of the NSIF and it is involved in the DCPR and error reporting workflows. It is able to visualize unmoderated DCPR requests and add additional information to them. This information shall reflect the recommendation of the NSIF to the CSI on whether the relevant DCPR request seems adequate or not.
| [R7](r7) | CSI reviewer | This actor represents a registered user that acts on behalf of the CSI and is able to approve or deny DCPR requests. It is also involved in the error reporting workflow.
| [R8](r8) | Portal content manager | This actor represents a registered user that is allowed to manage extra content on the system, such as the documentation sections, recent news, additional static sections, etc.
| [R9](r9) | System administrator | A user role that possesses full access permissions, being able to configure and maintain all aspects of the EMC and the DCPR.



### [General Requirements](general-requirements)

| Id | Description | Tracked in |
| -- | ----------- | ---------- |
| [RG01](rg01) | The EMC/DCPR system shall be available to any user that has an Internet connection and a web browser. The system shall be implemented with standard web technologies, not requiring end users to pre-install any proprietary software on their respective devices.
| [RG02](rg02) | User interface design elements shall match official guidelines laid out by the GCIS, NSIF, DALRRD.
| [RG03](rg03) | System shall implement a responsive User Interface (UI) that adapts to mobile platforms - target device form factors shall be: a) Entry level mobile phones and tablets; b) Consumer grade desktop computer workstations and laptops
| [RG04](rg04) | System shall follow established UI paradigms in order to present a familiar and logical interaction and UX.
| [RG05](rg05) | Portal must implement basic SEO techniques, such that it is promoted by Web search engines.
| [RG06](rg06) | System shall accommodate metadata records for all official base datasets identified by CSI. SASDI’s priority and design focus is on metadata describing official base datasets. Although it will also store and manage metadata describing value-added and other non-base datasets, it is the responsibility of the owners of those metadata records to ensure they are populated correctly and sufficiently to meetany requirements beyond the scope of official base data metadata requirements, such as Intellectual Property (IP) (all base datasets are simply State Copyright), security classification, sensitivity, confidentiality or complex domains.
| [RG07](rg07) | System shall accommodate metadata records for non-base datasets.
| [RG08](rg08) | Portal must have useful documentation and other learning resources.
| [RG09](rg09) | Actions taken on the portal shall be auditable. The system shall be able to track data editing operations and provide an audit trail that specifies which user performed the modification and on which date.

### [Functional Requirements](functional-requirements)

| Id | Description | Tracked in |
| -- | ----------- | ---------- |
| [RF01](rf01) | View public metadata records. All users shall be allowed to view public metadata records on the EMC.
| [RF02](rf02) | Search for existing metadata records or DCPR records by text. Text searches shall allow filtering of existing catalogue records by a number of their existing textual properties. This shall include: a) Title; b) Abstract; c) Unique Identifier (also referred to as record search).
| [RF03](rf03) | Search for existing metadata records or DCPR records by temporal extent. This type of search shall receive a user-supplied start and end date and use it as a filter option to match with the temporal information present on existing catalogue records. The following types of temporal search shall be supported: a) Start and/or end date; b) Recently added records.
| [RF04](rf04) | Search for existing metadata records or DCPR records by spatial extent. Spatial extent searches shall enable intersecting existing catalogue records’ own spatial extent with a user-supplied spatial query. This spatial query can take the form of one of the following:<br /><br />a) Arbitrary bounding box – User provides a rectangular area of interest by either drawing on an interactive map or providing a set of geographical coordinates;<br /><br />b) Known geometry – User selects one of the pre-existing spatial layers available in the system and then selects the feature to use as a spatial filter. The system shall feature at least the following spatial layers for filtering: National boundaries, Regional boundaries, Municipal boundaries;<br /><br />c) Proximity – User is able to select a point on an interactive map and draw a buffer area around that point, based on a proximity radius. The resulting circular geometry is used as the catalogue metadata spatial extent filter.
| [RF05](rf05) | Search for existing metadata records or DCPR records by organization.
| [RF06](rf06) | Search for existing metadata records by theme. The system shall support at least the following themes: a) SASDI theme; b) UN-GGIM fundamental data theme.
| [RF07](rf07) | Search for existing metadata records or DCPR records by arbitrary keywords.
| [RF08](rf08) | Combine several search filters in order to refine search operations. The system shall allow performing a logical addition of the search filters discussed on requirements [RF02](#rf02), [RF03](#rf03), [RF04](#rf04), [RF05](#rf05), [RF06](#rf06) and [RF07](#rf07)
| [RF09](rf09) | Search results shall present, for each catalogue record that is part of the search result set, the following properties: a) Graphical thumbnail; b) Spatial bounding box; c) Title; d) Abstract; e) Relevant date; f) User interface control to access further metadata details about the record; g) User interface control to access underlying dataset, if available online
| [RF10](rf10) | Create saved searches. Registered users shall be able to save search parameters in order to be able to reproduce a search query at a future date.
| [RF11](rf11) | Delete owned saved searches.
| [RF12](rf12) | Delete non-owned saved searches (admin role)
| [RF13](rf13) | View and search both public and private metadata records in owned organization. Users that are members of an organization shall be able to view and search all metadata records that belong to the organization, regardless of their publication status.
| [RF14](rf14) |
| [RF15](rf15) |
| [RF16](rf16) |
| [RF17](rf17) |
| [RF18](rf18) |
| [RF19](rf19) |
| [RF20](rf20) |
| [RF21](rf21) |
| [RF22](rf22) |
| [RF23](rf23) |
| [RF24](rf24) |
| [RF25](rf25) |
| [RF26](rf26) |
| [RF27](rf27) |
| [RF28](rf28) |
| [RF29](rf29) |
| [RF30](rf30) |
| [RF31](rf31) |
| [RF32](rf32) |
| [RF33](rf33) |
| [RF34](rf34) |
| [RF35](rf35) |
| [RF36](rf36) |
| [RF37](rf37) |
| [RF38](rf38) |
| [RF39](rf39) |
| [RF40](rf40) |
| [RF41](rf41) |
| [RF42](rf42) |
| [RF43](rf43) |
| [RF44](rf44) |
| [RF45](rf45) |
| [RF46](rf46) |
| [RF47](rf47) |
| [RF48](rf48) |
| [RF49](rf49) |
| [RF50](rf50) |
| [RF51](rf51) |
| [RF52](rf52) |
| [RF53](rf53) |
| [RF54](rf54) |
| [RF55](rf55) |
| [RF56](rf56) |
| [RF57](rf57) |
| [RF58](rf58) |
| [RF59](rf59) |
| [RF60](rf60) |
| [RF61](rf61) |
| [RF62](rf62) |
| [RF63](rf63) |
| [RF64](rf64) |
| [RF65](rf65) |
| [RF66](rf66) |
| [RF67](rf67) |
| [RF68](rf68) |
| [RF69](rf69) |
| [RF70](rf70) |
| [RF71](rf71) |
| [RF72](rf72) |
| [RF73](rf73) |
| [RF74](rf74) |
| [RF75](rf75) |
| [RF76](rf76) |
| [RF77](rf77) |
| [RF78](rf78) |
| [RF79](rf79) |
| [RF80](rf80) |
| [RF81](rf81) |
| [RF82](rf82) |
| [RF83](rf83) |
| [RF84](rf84) |


### [Non-Functional Requirements](non-functional-requirements)

| Id | Description | Tracked in |
| -- | ----------- | ---------- |
| [RNF01](rnf01) | System shall be as fault-tolerant as feasible. Main components of the system shall be deployed with a redundancy strategy spanning multiple physical nodes in order to avoid single points of failure. This needs to be planned according to the hardware made available for the project execution.
| [RNF02](rnf02) | System shall be implemented in a way to maximize availability. Availability target shall be of 24 * 365 hours – this project does not include an SLA contract though, so this is to be met on a best effort basis, according to the negotiated contract.
| [RNF03](rnf03) | Portal must load as quickly as possible. Target shall be to get a maximum page load time of 5 seconds on a standard laptop with a 10Mbps Internet connection.
| [RNF04](rnf04) | Portal shall be compatible with major web browsers released since 2019 – this includes desktop and mobile browsers.
| [RNF05](rnf05) | System must implement standard security measures in order to prevent malicious attacks. At the very least, it shall implement the following: a) Encrypt web traffic with Transport Layer Security (TLS); b) Will not expose databases, message queues and other internal services to the public Internet; c) Assign access controls to the system infrastructure according with the principle of least privilege, i.e. to not provide more privileges than absolutely necessary
| [RNF06](rnf06) | System must implement an automated backup strategy in order to prevent data loss. Moreover, backups shall be stored on a physically separated location.
| [RNF07](rnf07) | System recovery from a previous backup shall be implemented in a way to minimize downtime.