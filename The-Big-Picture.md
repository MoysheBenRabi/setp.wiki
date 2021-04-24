MXP protocol is responsible for 3d scene synchronization. There are several other functional areas which are needed to build a distributed virtual environment. This chapter describes these other areas and their relation to MXP protocol.

![Illustration of the big picture](/MoysheBenRabi/setp/wiki/images/mxp_big_picture.png?raw=true)

*Illustration of the big picture.*

# Bubble Cloud Model

Networked virtual environments (Cloud) consist of simulations nodes (Bubble). One bubble has cubic or spherical volume. Bubbles in a simulation cloud do not necessarily form a cubic lattice. Bubbles may be sized and placed using various strategies. Bubbles can overlap. Locations in messages are always presented in local simulation coordinates relative to the center of the source bubble or parent object. Each bubble is linked to coexisting and adjacent bubbles to enable object perceptions, interactions and handovers between bubbles. Client (Participant) is connected to a single bubble at a time which is responsible for routing information from adjacent bubbles. Object is simulated by one bubble at a time even if it is located in shared volume. Handover is a process where object is handed over from one bubble to another in analogy with mobile devices and base stations.

![Illustration of MXP bubble model architecture](/MoysheBenRabi/setp/wiki/images/mxp_bubble_model_architecture.png?raw=true)

# Identity Management

Identity management, authentication and authorization are well established areas. Identities are managed by open identity providers. Participant identity is represented by OpenId URL. Participant may authenticate to identity provider by any means available. Identity provider hands out OAuth tokens to participant. These tokens are then used to to authenticate to bubbles and other services. Bubbles and other services verify the tokens by invoking verification requests to the identity provider. This process can be optimized by using session authentication where client is authenticated only once per session by validating the one time token against identity service provider. After this the session is trusted. To avoid man in the middle attacks both MXP and HTTP connections should be encrypted. See [OpenId](https://en.wikipedia.org/wiki/Openid) and [OAuth](https://en.wikipedia.org/wiki/OAuth) for detailed description.

User groups are well established pattern for managing access rights for large groups of people. Groups can be succesfully applied to distributed systems by identity providers or specialized group identity providers. Group identity providers persist group hierarcies and member lists. Group identities are exposed as security principals through standard identity provider interfaces. Group identity is similar to user identity all though it is not possible to authenticate directly as a group. These group identities can be bound to access lists the same way as user identities.

# Inventory Management

Inventories are analogous to remote file systems with metadata support. Users and groups own inventories where data can be stored. Inventory service can be freely acquired from any compliant provider. Inventory service is not bound to the identity provider or home bubble of the owner. Each user and group can have zero to many inventories. See [OpenSimulator AssetServer Proposal](http://opensimulator.org/wiki/AssetServerProposal/ClientDocs) for detailed description of a protocol proposal.

![Illustration of MXP service architecture](/MoysheBenRabi/setp/wiki/images/mxp_service_architecture_3.png?raw=true)

*Illustration of MXP service architecture.*

# Asset Management

Asset management, storage and delivery are challenging from ideological, theoretical and engineering view points. MXP is not an asset delivery protocol. In ideological level it is enough to state that any asset can easily be extracted with a specialized client. Because of this there is no feasible technological way to absolutely protect assets from theft in an open system. MXP currently relies on the same model as world wide web does. If a better model is introduced it will be adopted. In practice this means that assets are delivered to all connected participants by the asset cache of a bubble over HTTP. This allows for bubble to track asset integrity and load balance asset delivery. Original assets are stored in an inventory of user or group.

When user creates an object he assigns his own inventory or group inventory as the object home inventory. The assigned inventory contains assets of the object. This inventory is then used by bubble to load the assets to local cache for further delivery to clients. In this scheme the asset distribution is load balanced through bubbles and inventory owners can control spread of their objects by limiting the bubbles which may access the inventory in question. Asset ids are all always assigned by inventories according to the proper UUID generation algorithm which will effectively remove threat of id collisions between assets from different inventories.

Defining home inventory to object offers both the object metadata persistent storage location and aggregate asset storage location. Multiple objects can share assets but only inside one inventory. Furthermore this information architecture allows for reference counting and carbage collection inside single inventory provider. It can also be argued that object home inventory elegantly solves problem of asset delivery when object is handed over from bubble to bubble. This is especially true for bubbles from different providers which do not share back end services.

It is good to consider supporting identification of assets by traditional urls. Some public asset servers could be www servers or svn http servers. All 3d modeling programs are refering to aggregate assets using file paths. It would be easy to upload the model to SVN http server and then using viewer pull out the model and aggregate assets for viewing. This could be alternative asset distribution model. It could work through bubble asset cache or directly from viewer to the http server.

See [OpenSimulator AssetServer Proposal](http://opensimulator.org/wiki/AssetServerProposal/ClientDocs) for detailed description of a protocol proposal.

## Asset file format candidates

* Models and animations: [Collada](https://www.khronos.org/collada)
* Textures: [Portable Network Graphics (PNG)](https://www.w3.org/TR/PNG)
* Music and sounds: [Ogg](https://www.xiph.org/ogg)



