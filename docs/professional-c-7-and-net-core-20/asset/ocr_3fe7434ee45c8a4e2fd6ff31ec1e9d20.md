number that is the listening port used by the Kestrel server hosting ASP.NET Core. The option -it starts the container interactive with a terminal; thus, when the command completes, you type in the command prompt of the container. The option --rm removes the command if it already exists before the container is downloaded again. The last part of the command specifies the image to be pulled from the hub and started. The image microsoft/dotnet contains the .NET Core SDK with the command-line tools.

> NOTE microsoft/dotnet pulls the latest microsoft/dotnet Docker image with the released SDK. By adding tags to the name, you can pull specific versions and also pull a version with just the runtime that can be used for production. microsoft/dotnet:version-sdk retrieves the .NET Core SDK, microsoft/dotnet:version-runtime an image with the runtime, and microsoft/dotnet:version-runtime-deps a smaller image that doesn't include the runtime but does include the native binaries needed for hosting self-contained apps. Self-contained apps are explained in Chapter 1, ".NET Applications and Tools". Details on the images are available at https://hub.docker.com/t/microsoft/dotnet/.

When you start the command, the image is pulled from the Docker hub, started, and you can enter in the Docker container. Let's create an ASP.NET Core MVC application and start it with the following commands:

```
# mkdir websample
# cd websample
# dotnet new mvc
# dotnet restore
# dotnet build
# dotnet run
```

Now you can access http://localhost:8000 from a browser outside of the container and access the ASP.NET Core website in the container. From outside the Docker container, you can use the command

+   > docker images

to see all the downloaded images and

+   > docker container list

to see the active containers running. This is a shorthand notation:

+   > docker ps

# Creating a Dockerfile

With the commands used so far, you've seen how to pull and run a Docker container. Next let's create a custom Docker image that runs an ASP.NET Core application. This time, you create a release build and build a publish package.

First, you use the ASP.NET Core CLI to create an ASP.NET Core MVC web application. Passing -c Release to the dotnet build command builds release code. The option -o ./Publish for the dotnet publish command writes the output for publishing in the Publish subdirectory.

```
> mkdir DockerSample
> cd DockerSample
> dotnet new mvc
> dotnet restore
> dotnet build -c Release
> dotnet publish -c Release -o ./Publish
```