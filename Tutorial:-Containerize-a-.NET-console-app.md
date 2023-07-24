- [Introduction](#introduction)
- [The System](#the-system)
- [The Application](#the-application)
- [The Dockerfile](#the-dockerfile)
- [The Container](#the-container)
- [Troubleshooting](#troubleshooting)

---

### Introduction
This demo aims to show you how quickly you can create and containerized .NET console application.  
- Suitable for rapid development
- Original article: https://learn.microsoft.com/en-us/dotnet/core/docker/build-container?tabs=windows
- SDK and Runtime: `8.0-preview`

---
### The System
- Run `dotnet --info` command to determine which SDK you're using

This example is baked on MacOS and have the following:
  - .NET SDK: `8.0.100-preview.6.23330.14` 
  - .NET runtime: `8.0.0-preview.6.23329.7`

---

### The Application
Be wise and choose/create working directory for this walktrough.

- In your favorite shell execute `dotnet new console -o App -n DotNet.Docker`
- Switch to directory with `cd App` then `dotnet run`. This will outputs in the terminal `Hello World!`
- `code .` for **VS Code** or optionally use **Notepad++**
- Replace within `Program.cs` file the following code that counts numbers every second:
```csharp
var counter = 0;
var max = args.Length is not 0 ? Convert.ToInt32(args[0]) : -1;
while (max is -1 || counter < max)
{
    Console.WriteLine($"Counter: {++counter}");
    await Task.Delay(TimeSpan.FromMilliseconds(1_000));
}
```

- Execute `dotnet run`
- Try it with `dotnet run -- 5` to count to five

---

### The Dockerfile
Create `Dockerfile` within the `App` directory and copy/paste the example from below:
```docker
FROM mcr.microsoft.com/dotnet/sdk:8.0-preview AS build-env
WORKDIR /App

# Copy everything
COPY . ./
# Restore as distinct layers
RUN dotnet restore
# Build and publish a release. This command will compiles the app into the out folder.
RUN dotnet publish -c Release -o out

# Build runtime image
FROM mcr.microsoft.com/dotnet/aspnet:8.0-preview
WORKDIR /App
COPY --from=build-env /App/out .
ENTRYPOINT ["dotnet", "DotNet.Docker.dll"]
```
- Execute `docker build -t counter-image -f Dockerfile .`

---

### The Container
Now that you have an image that contains your app, you can create a container. First, create a new container that is stopped.

- To create a container  called `core-counter` based on the `counter-image` image execute:
  - `docker create --name core-counter counter-image` . 
  - To see a list of all containers, use the `docker ps -a` command
- Connect
  - `docker start core-counter`
  - Then with `docker ps` to see the containers that are running
- Run
  - single run: `docker run -it --rm counter-image`
  - passes parameters into the execution of the .NET app: `docker run -it --rm counter-image 7`

NOTE: With `docker run -it`, the `Ctrl+C` command will stop process that is running in the container, which in turn, stops the container. Since the `--rm` parameter was provided, the container is automatically deleted when the process is stopped.

---

### Troubleshooting
- [Create a Docker registry service connection](https://learn.microsoft.com/en-us/azure/devops/pipelines/ecosystems/containers/publish-to-acr?view=azure-devops&tabs=dotnet-core%2Cportal%2Cmsi#:~:text=the%20AcrPull%20role.-,Create%20a%20Docker%20registry%20service%20connection,-Managed%20Service%20Identity)

---