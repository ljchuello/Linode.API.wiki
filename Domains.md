## Get all Domains

This is a collection of Domains that you have registered in Linode’s DNS Manager. Linode is not a registrar, and in order for these to work you must own the domains and point your registrar at Linode’s nameservers.

```csharp
LinodeClient linodeClient = new LinodeClient("apikey");

// Get All
List<Domain> list = await linodeClient.Domain.Get();
```

## Get a Domain

This is a single Domain that you have registered in Linode’s DNS Manager. Linode is not a registrar, and in order for this Domain record to work you must own the domain and point your registrar at Linode’s nameservers.

```csharp
LinodeClient linodeClient = new LinodeClient("apikey");

long domainId = 2872605;

// Get
Domain domain = await linodeClient.Domain.Get(domainId);
```