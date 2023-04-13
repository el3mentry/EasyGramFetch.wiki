## Owning a VM


Buy or somehow get credits for hosting a Virtual Machine.
In this case we have used Microsoft Azure. The way we received free $100 credits for Azure valid for 1 year is via GitHub Student Benefits package.
As of April 2023, the package also provides with DigitalOcean $200 credits with 1 year validity.

## Setup of VM

Setting up a VM is quite easy. Make sure your VM uses atleast 2GB RAM initially. Also, make sure the bot IG account and the server are from the same region to avoid suspicion detection.After the entire setup is done, you can downgrade your server resources.

Use this tutorial if you are not familiar with VM setup procedure:
https://learn.microsoft.com/en-us/azure/virtual-machines/linux/quick-create-portal?tabs=ubuntu

While setting up the VM, please make sure your public key & private key files are stored securely in your .ssh folder.

## Connecting to your VM

Use this tutorial to connect to your VM:

https://learn.microsoft.com/en-us/azure/virtual-machines/linux-vm-connect?tabs=Linux

You can also use this command to connect to your VM : `ssh -i C:\\Users\\harsh\\.ssh\\private-key-file user@ipaddress`

### Permissions

* Local ssh public key file should have - `700` permission, local ssh private key file should have - `644` permission.

* To have other people connect to your VM make sure that their ssh public key is inside of `authorised_keys` file in .ssh/ directory.
The file should be `600` permission while the .ssh/ directory should be `700`.

* Change permissions using the `chmod` command.


Sometimes it might be necessary to have server folder and files not owned by the ‘root’ user but the normal user. change the owner using the `chown` command.

Follow this article for detailed instructions:
https://aws.amazon.com/premiumsupport/knowledge-center/new-user-accounts-linux-instance/