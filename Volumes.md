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

## Update

Updates a Volume that you have permission to `read_write`.

```csharp
LinodeClient linodeClient = new LinodeClient("apikey");

// Get volume
Volume volume = await linodeClient.Volume.Get(2035297);

// Change name
volume.Label = "new-name-volume";

// Update
volume = await linodeClient.Volume.Update(volume);
```

## Delete

Deletes a Volume you have permission to `read_write`.

* **Deleting a Volume is a destructive action and cannot be undone.**

* Deleting stops billing for the Volume. You will be billed for time used within the billing period the Volume was active.

* Volumes that are migrating cannot be deleted until the migration is finished.

```csharp
LinodeClient linodeClient = new LinodeClient("apikey");

// Get volume
Volume volume = await linodeClient.Volume.Get(2035297);

// You can delete it by passing the object as a parameter
await linodeClient.Volume.Delete(volume);

// You can also delete it by passing the ID as a parameter.
await linodeClient.Volume.Delete(2035297);
```