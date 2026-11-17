```
if (response.IsSuccessStatusCode)
{
    return await response.Content.ReadAsStringAsync();
}
else
{
    throw new Exception("Failed to fetch data");
}
}
}

// Usage
DataService service = new DataService();
Task<string> dataTask = service.GetDataAsync();
```