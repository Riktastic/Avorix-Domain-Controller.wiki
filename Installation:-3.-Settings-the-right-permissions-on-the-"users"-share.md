# 3. Settings the right permissions on the "users"-share
1. Log on the client computer in as the Active Directory Administrator account.
1. Give the "users"-share the following share permissions:

    Principal | Access
    ----------|-------
    Authenticated Users | Read & execute
    Domain Admins | Full control
    
1. Give the "users"-share the following filesystempermissions:

    Principal | Access | Applies to
    ----------|--------|-----------
    Authenticated Users | Read & execute | This folder only
    CREATOR OWNER | Full control | Subfolders and files only
    Domain Admins | Full control | This folder, subfolders and files
    
1. Disable the permission"Inheritance".

#Well done! The installation process is now completed! Stay tuned for updates on our script.