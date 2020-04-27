## GPO Remote Desktop W1 and W2
* On MGMT01, add new Group Policy Management role features
* Under Group Policy, create a new Organization Unit named RemotelyW1W2
* In RemotelyW1W2, create new GPO named RemoteDesktopW1W2
* In new GPO → Computer Configuration → Policies → Administrative Templates → Windows Components → Remote * * Desktop Services → Remote Desktop Session Host → Connections → Allow users to connect … → Enable
![image](https://user-images.githubusercontent.com/54678845/80405234-57ec6600-8890-11ea-9d7a-82e9e5d51a31.png)

* Enable Force and Link

![image](https://user-images.githubusercontent.com/54678845/80405251-5d49b080-8890-11ea-93c9-0039225be957.png)

* Under AD Users and Computers, add W1 and W2 to RemotelyW1W2

![image](https://user-images.githubusercontent.com/54678845/80405268-620e6480-8890-11ea-9041-fada1b0575f6.png)

* On wks01 and wks02, cmd → gpupdate /force
* In Firewall, allow Remote Desktop rule in both wks01 and wks02
* Run Remote Desktop Connection on WKS01, type WKS02 full name and password

![image](https://user-images.githubusercontent.com/54678845/80405301-69ce0900-8890-11ea-82b7-ba1f53a20e1a.png)

## GPO Wallpaper for domain users
* Create new 2 users for this test called gpo.user1 and gpo.user2 (Ch@mpl@1n!20)
* Add 2 users to the domain admin group
* Under Group Policy Management, create a new Organization Unit named Wallpaper Policy
* Create a new GPO named WallPolicy
* In new GPO → Edit → User Configuration → Policies → Administrative Templates → Desktop → Desktop:	
    * Enable Active Desktop
    * Enable Desktop Wallpaper → edit Wallpaper Name

![image](https://user-images.githubusercontent.com/54678845/80405316-6e92bd00-8890-11ea-8e51-cbf9d88cae3b.png)

* At Wallpaper name, use UNC path instead of local path

![image](https://user-images.githubusercontent.com/54678845/80405358-7fdbc980-8890-11ea-9858-335d31f4ac41.png)

* Enable Enforced and Link

![image](https://user-images.githubusercontent.com/54678845/80405371-85d1aa80-8890-11ea-98a0-85d53f78f946.png)

* Add gpo.user1 and gpo.user2 to new OU

![image](https://user-images.githubusercontent.com/54678845/80405393-8cf8b880-8890-11ea-9fcd-1ebe5ae4e14a.png)

* on w1, w2, and mgmt2, run _gpupdate /force_
* Log out and log back in to apply changes

## GPO move user-profiles and home directory to DFS on W1/W2
* On mgmt01, add DFS01 and DFS02 as a server
* Install File Server role on both DFS01 and DFS02 server
* On DFS01 → Computer Management → Shared Folders → Shares → create a new shared folder named ‘dfs’ with the path c:\dfs1 and allows Admins full access & others read-only access

![image](https://user-images.githubusercontent.com/54678845/80405439-9b46d480-8890-11ea-95ca-50e3d4ec4bd5.png)

* On DFS02, create dfs2 shared folder with the path c:\dfs2

![image](https://user-images.githubusercontent.com/54678845/80405618-d943f880-8890-11ea-81ee-1a989b5367fd.png)

* On WKS01, under AD account, access to 2 shared and create 2 files on dfs01 and dfs02

![image](https://user-images.githubusercontent.com/54678845/80405468-a7cb2d00-8890-11ea-8bf2-d4db77f4a5e9.png)

* install DFS Management Tools feature on MGMT01
* Add DFS Namespace and DFS Replication roles on MGMT01
* Add DFS Replication role to both DFS01 and DFS02
* On MGMT01 → DFS Management → Make a new Namespace server
