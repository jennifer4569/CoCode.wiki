# Welcome to the CoCode wiki!

## Register Account
1. To register for an account, go to your terminal, and run the following command: `ssh guest@161.35.48.64`
1. It well then prompt you for a password. Type in the following: `guest`
1. Afterwards, run the command: `./guest_add_user.sh USERNAME PASSWORD`, where `USERNAME` is the username you wish to register your account with, and `PASSWORD` is the account's password.
1. After that, type `exit`.
1. To test if your account has been successfully set up, run the following command: `ssh USERNAME@161.35.48.64` , where `USERNAME` is your new username. Enter your password when prompted. If you see `USERNAME@ubuntu-cocode:~$`, then that means you have successfully made an account.
   - NOTE: Because of limited space, there is a maximum number of users. If you're running into issues registering for an account, feel free to open an issue.

## Adding SSH Key
To properly use our application, you must have an SSH key set up for your account.
1. First, generate a key. To do so, open up your terminal, and run the following command: `ssh-keygen`. **Press enter three times.**
1. After you have generated your key, run the following command: `ssh-copy-id -i ~/.ssh/id_rsa.pub USERNAME@161.35.48.64`, where `USERNAME` is your username.
1. Now the SSH key should be set up. Try running `ssh USERNAME@161.35.48.64`. If it doesn't prompt you for a password, then the SSH key was successfully set.

