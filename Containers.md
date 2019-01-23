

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
   1. This could be done in Visual Studio by right clicking on the project > Add > Container Orchestrator Support. Then select "**Docker Compose**"
![Visual Studio add DockerFile](https://github.com/andrusw/Azure/blob/master/images/VSDockerFile.png)
   2. Or manually create, which ends up being less of a headache. [DockerFile Example](https://github.com/andrusw/Azure/blob/master/Containers/dukenukemquotes/dukenukemquotes/DockerFile)


