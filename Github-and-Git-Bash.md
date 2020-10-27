Create a Github Account if you have not already: [Here](https://github.com/)
Git Bash Download - [Download Here](https://git-scm.com/download/win)

Once Git Bash is installed, the following commands will set up your Git:

* `$ git config --global user.name "Your name here"`
* `$ git config --global user.email "your_email@example.com"`
* `$ git config --global color.ui true`

# SSH Keys

## Generating SSH Keys
Generating the SSH Keys is the next step to successfully use Github. Complete the keys as prompted in the Git Bash window. **Remember**: Public keys are the keys that are public and can be shared while Private keys remain private and should never be shared. 

* `$ ssh-keygen -t rsa -C "your_email@example.com"`

Now you will need to add the Private Key: 
 1. Start the ssh-agent and you will receive a PID number if successful: 

* `$ eval $(ssh-agent -s)`

2. Add the private key command, you may need to adjust the file location and add the name of the key file. Input the passphrase as requested.

* `$ ssh-add ~/.ssh/id_rsa`

## How to Add SSH Keys
Once the key is generated you can find it within the file directory you created it on your local machine. You can now add it to Github: 

1. Sign in to your Github if you have not already.
2. Go to your **Account Settings** (upper right corner of the screen).
3. Select **SSH Keys** on the left toolbar.
4. Select **Add SSH Key** on the upper right of the screen. 
5. Label your key accordingly and paste your public key in the space below the label. 
> The public key will start with ssh or ecdsa, while the private key will start with a ------Begin Certificate---. 
6. To test if your add of the key was successful, you may run the following command in Git Bash 

* `$ ssh -T git@github.com`

7. The command should produce something like this as a response if successful. 
* `Hi username! You've successfully authenticated, but Github does not provide shell access`.

# GIT Bash Commands Cheat Sheet 

## Changing Repositories






