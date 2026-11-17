```
{
    return await response.Content.ReadAsStringAsync();
}
else
{
    throw new HttpRequestException($"Error downloading: {response.StatusCode}");
}
}
}
}
```

**2. Connection Pooling:** Utilize connection pooling mechanisms provided by network libraries to efficiently manage and reuse network connections, reducing connection establishment overhead.

```
csharp
public async Task<string> DownloadWithConnectionPoolingAsync(string url)
```