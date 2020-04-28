## Create Linux-Admin Security Group

* On MGMT01 in Server Manager, go to the Active Directory Users and Computers
* Create a new group and name it "Linux-Admins"
* Add users to the group

![image](https://user-images.githubusercontent.com/54678845/80428885-ed035500-88b8-11ea-8d9f-91fb4130330c.png)

## Give Linux-Admin Group Sudo Privileges
* On Util, Add the following to /etc/sudoers

[image](https://user-images.githubusercontent.com/54678845/80429495-3b652380-88ba-11ea-9438-291ac5e6aded.png)

* When logged in as a user in the Linux-Admin group, sudo -i gives root access

![image](https://user-images.githubusercontent.com/54678845/80430392-7c5e3780-88bc-11ea-8082-2f2d58ddee2d.png)

* When attempting root access with a user not in the linux-admin group, they are denied

![image](https://user-images.githubusercontent.com/54678845/80430468-b0395d00-88bc-11ea-8ca2-4ab27e6789ed.png)