Lab ADDS / Group Policy


**OU Structure Creation**

Step 1

-Open up Active Directory Users and create an organizational unit called SYS255

-Within SYS255 create child OU's called Accounts, Computers, and Groups (This is where you are going to be putting the fields we are creating next)

Step 2

-Within the Accounts OU you create 3 users: Alice, Bob, Charlie 

-When creating new Accounts you are able to set the password and pick whether the user gets to create a new password 


Step 3

-Bring wks01 from max.local/computers to SYS255/computers

-Create a new group in the groups OU 

-create a global security group called custom-desktop with users Alice and Bob 



**Group Policy**

-Open Group Policy Managment from tools in the server manager

-Open Domains then open max.local

-Create a new group policy object in the SYS255 OU
"
Step 1:

-Add the custom-desktop group created earlier to the Security Filter

Step 2:

-Remove Authenticated Users from the Security Filter

Step 3:
-Add domain computers

Step 4:
-Delegation tab -> Advanced (Uncheck Apply Group Policy, Select Deny)

**How to delete the recycling bin**

-right click sys255-desktop and click edit

-go to userconfiguration\policies\desktop\

-enable "Remove Recycle Bin icon from desktop

**How to disable last login**

-Create a new GPO in SYS255\Computers OU called DisableLastLogin

-edit and go to Windows Settings\Security Settings\Security Options then edit the policy so that the "Do not display last user name" is enabled

