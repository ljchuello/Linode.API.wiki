## Get All

Returns a paginated list of Linodes you have permission to view.

```csharp
LinodeClient linodeClient = new LinodeClient("apikey");

// Get all
List<LinodeInstance> list = await linodeClient.LinodeInstance.Get();
```

## Get One

Get a specific Linode by ID.

```csharp
LinodeClient linodeClient = new LinodeClient("apikey");

long instanceId = 52767381;

// Get One
LinodeInstance linodeInstance = await linodeClient.LinodeInstance.Get(instanceId);
```

## Create Linode (Simple)

Creates a Linode Instance on your Account. In order for this request to complete successfully, your User must have the add_linodes grant. Creating a new Linode will incur a charge on your Account.

Linodes can be created using one of the available Types. See [Types List](https://github.com/ljchuello/Linode.API/wiki/Linode-Types) to get more information about each Type’s specs and cost.

Linodes can be created in any one of our available Regions, which are accessible from the [Regions List](https://github.com/ljchuello/Linode.API/wiki/Regions) endpoint.

**Important:** You must be an unrestricted User in order to add or modify tags on Linodes.

```csharp
LinodeClient linodeClient = new LinodeClient("apikey");

string label = "mySuperServerLinode";
string regionId = "eu-central";
string linodeTypeId = "g6-nanode-1";
string imageId = "linode/debian11";
string rootPassword = "krGNsg7oPxWTYS^q*KWL8HkHC2nJRUDjE*wT";

// Create
LinodeInstance linodeInstance = await linodeClient.LinodeInstance.Create(
    label,
    regionId,
    linodeTypeId,
    imageId,
    rootPassword
);
```