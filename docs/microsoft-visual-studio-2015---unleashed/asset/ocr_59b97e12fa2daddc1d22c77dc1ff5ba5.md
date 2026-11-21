```
services.AddEntityFramework()
    .AddSqlServer()
    .AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(Configuration
    ["Data:DefaultConnection:ConnectionString"]))
    .AddDbContext<CustomerDbContext>(options =>
    options.UseSqlServer (Configuration
    ["Data:DefaultConnection:ConnectionString"]));
```