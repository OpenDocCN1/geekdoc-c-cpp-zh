# Creating an application with Docker support

While creating a new .NET application from Visual Studio, we can select the Enable Docker option. This will also prompt us to select the Docker OS, which can be either Windows or Linux, as figure 11.11 demonstrates:

![](bbox=[0.245, 0.26, 0.755, 0.58])

Figure 11.11: Creating an application with Docker support

Once the application project is created, a file with the name of Dockerfile will be placed inside the project folder. Its content will be similar to the following:

```
FROM mcr.microsoft.com/dotnet/aspnet:7.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 443

FROM mcr.microsoft.com/dotnet/sdk:7.0 AS build
WORKDIR /src
COPY ["WindowsContainerExample/WindowsContainerExample.csproj", "WindowsContainerExample/"]
RUN dotnet restore "WindowsContainerExample/WindowsContainerExample.csproj"
```