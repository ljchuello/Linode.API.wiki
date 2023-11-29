## Get All

Returns a paginated list of Volumes you have permission to view.

```csharp
LinodeClient linodeClient = new LinodeClient("apikey");

// Get All
List<Volume> list = await linodeClient.Volume.Get();
```

## Get One

Get information about a single Volume.

```csharp
LinodeClient linodeClient = new LinodeClient("apikey");

long volumeId = 2035197;

// Get All
List<Volume> list = await linodeClient.Volume.Get(volumeId);
```

## Create

Creates a Volume on your Account. In order for this to complete successfully, your User must have the `add_volumes` grant. Creating a new Volume will start accruing additional charges on your account.

```csharp
LinodeClient linodeClient = new LinodeClient("apikey");

string label = "megaVolume";
long size = 25;
long linodeId = 52485587;

// Create volume
Volume volume = await linodeClient.Volume.Create(label, size, linodeId);
```