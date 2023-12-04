## Get All Record DNS

Returns a paginated list of Records configured on a Domain in Linode’s DNS Manager.

```csharp
LinodeClient linodeClient = new LinodeClient("apikey");

long domainId = 2872928;

// Get all
List<RecordDns> list = await linodeClient.Domain.GetRecordDns(domainId);
```

## Get One Record DNS

View a single Record on this Domain

```csharp
LinodeClient linodeClient = new LinodeClient("apikey");

long domainId = 2872928;

long recordDnsId = 32484370;

// Get one
RecordDns recordDns = await linodeClient.Domain.GetRecordDns(domainId, recordDnsId);
```