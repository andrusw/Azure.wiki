# Contents

<a href='https://github.com/andrusw/Azure/wiki/Containers#setup'>Setup</a><br/>
<a href='https://github.com/andrusw/Azure/wiki/Containers#create-image'>Create Image</a><br/>



# Setup

1. Install Docker for Windows: [https://docs.docker.com/docker-for-windows/install/ ](https://docs.docker.com/docker-for-windows/install/ )
   1. Make sure Virtualization is enabled: Open Task Manager > More Details > Performance and look for "**Virtualisation: Enabled**" 
![Task Manager Virtualization](https://github.com/andrusw/Azure/blob/master/images/taskmanagervirtualisation.png)
   2. Make sure Hyper-V is enabled: Go to Windows Features > Turn Windows features on or off > Hyper V and verify the boxes are checked or black square. 
![Enable Hyper V](https://github.com/andrusw/Azure/blob/master/images/enablehyperv.png)
   3. Allow Docker to turn on Containers. 
![Docker Enable Containers](https://github.com/andrusw/Azure/blob/master/images/dockercontainersnotenabled.png)

2. Share your hard drive with Docker. Right-click on the docker (whale image) in the system tray, go to settings > share drive and click on the hard drive(s) to share ![Docker Share C Drive](https://github.com/andrusw/Azure/blob/master/images/dockerShareDrive.png) If you're not on your company's domain or using Azure Active Directory, then you might have noticed that the shared drive resets back to being unshared. The easy fix is to create a local account. 
   1. Open Settings and navigate to Accounts > Other people > Add User to this PC > I don't have this person's sign-in information > Add a user without a Microsoft account > Create an account for this PC and enter the username. 
   2. Make the new account be an Administrator of the machine. 


# Create Image

1. Create/Update project with new code. Recommend: [Visual Studio](https://visualstudio.microsoft.com/vs/community/) or [Visual Studio Code](https://code.visualstudio.com/) for a programming IDE. 

2. In powershell run: `docker pull microsoft/dotnet` to get all available images from Microsoft.

3. Create a DockerFile. 
   * This could be done in Visual Studio by right clicking on the project > Add > Container Orchestrator Support. Then select "**Docker Compose**" More Info:[VS Docker Setup Info](https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/docker/visual-studio-tools-for-docker?view=aspnetcore-2.2)

![Visual Studio add DockerFile](https://github.com/andrusw/Azure/blob/master/images/VSDockerFile.png)

   ### -or- 

   * Manually create, which ends up being less of a headache. Just drop the file in the same level as the .csproj [DockerFile Example](https://github.com/andrusw/Azure/blob/master/Containers/dukenukemquotes/dukenukemquotes/DockerFile)

4. Build. Compile the code to produce your dll and then in powershell:
  
```powershell 
#build using the dockerfile, replace <tag> with something like: dev, prod, v1, etc...
> docker build -t <tag> . 
```


   Results:
>    Sending build context to Docker daemon   1.97MB<br/>
>    Step 1/5 : FROM microsoft/dotnet:1.1-runtime AS base<br/>
>     ---> 04df21c954d0<br/>
>    Step 2/5 : WORKDIR /app<br/>
>     ---> Using cache<br/>
>     ---> 55f8f932b5f5<br/>
>    Step 3/5 : COPY /bin/Debug/netcoreapp1.1/publish/ .<br/>
>     ---> Using cache<br/>
>     ---> b70242b0f3db<br/>
>    Step 4/5 : COPY quotes.json .<br/>
>     ---> Using cache<br/>
>     ---> 9e95037d294c<br/>
>    Step 5/5 : ENTRYPOINT ["dotnet", "dukenukemquotes.dll"]<br/>
>     ---> Using cache<br/>
>     ---> a0a5ac02681e<br/>
>    Successfully built a0a5ac02681e<br/>
>    Successfully tagged duke:latest<br/>
>    SECURITY WARNING: You are building a Docker image from Windows against a non-Windows Docker host. All files and   directories added to build context will have '-rwxr-xr-x' permissions. It is recommended to double check and reset permissions for sensitive files and directories.

Verify the image was created:
```powershell
#List all images
docker image --all
```

Results:
> REPOSITORY                                    TAG                 IMAGE ID            CREATED             SIZE<br/>
> duke                                          latest              a0a5ac02681e        17 hours ago        253MB<br/>
  
Build the container and run it. 

```powershell
#Create container replace <containerName> with something unique, and used newly created image name (e.g. duke)
docker run --name <containerName> <imageName>
```

To login into the container using an interactive terminal:

```powershell
docker run -it --name <containerName> <imageName>
```

![Docker Root Login](https://github.com/andrusw/Azure/blob/master/images/dockerrootlogin.png)
