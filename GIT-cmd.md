 

If this is your first time USING GIT, some settings should be set: 

```
## Configuration
git config --global user.email "some@gmail.com" 
git config --global user.name "My Name" 
git config --global push.default simple 
```
 

If this is the first time you are using this project:  

Clone repository 
```
git clone XXX 
 
### Repo name, XXX, is gotten from the git project page. 
### In this case, it is 

git clone http://piston.tbs:1080/treebox/test-tools.git 
```

These are the steps to follow if you have clone the repo before (your new Step 1) : 

Every time, before you want to do anything, pull the latest from the remote repo. 
```
git checkout master 
git pull --rebase
```
 
Copy, edit or remove the files physically from Windows Explorer. 

----

# Setup SSH Keys (GIT) 

The setting up of SSH Keys for GIT, will be done on two different interfaces 
- Terminal ( Windows: GIT BASH, Linux/Mac: iTerm ) 
- GIT interface ( Web ) 

## From TERMINAL 
```sh
### Go into the following folder: 
$ cd ~/.ssh 
```

If you do not have id_rsa & id_rsa.pub, its okay. They are (respectively) the Private and Public Key that you can use for your GIT SSH. 

We will create new ones for ECDSA / ED25519.
```
ssh-keygen -t ed25519 -C "myName@email.com"

### Make sure saved to the ".ssh" folder 
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/user/.ssh/id_ed25519):

### Specify a Password/Passphrase
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
```

A private and public key will now be generated
```
-rw-------  1 user_name user_name  1766 Jul  7  2015 id_ed25519      << PRIVATE key
-rw-r--r--  1 user_name user_name   414 Jul  7  2015 id_ed25519.pub  << PUBLIC  key
-rw-------  1 user_name user_name 12892 Feb  5 18:39 known_hosts
```


## From WEB ( gitlab / github / gitxxx Website )

First of all, you should have created both a Private and Public key in the previous step.

The PRIVATE key starts and end with the following, NEVER EVER SHARE THIS with ANYONE:
```
-----BEGIN RSA PRIVATE KEY-----
...
-----END RSA PRIVATE KEY-----
```

The PUBLIC key looks like this
```
ssh-ed25519 AAAASp1d2rM1lEsM0RALE5aaaaThoraaaaUWSwa2ySMlnePrECi0So/yc3pQmPSTZoU3g miraBell@RhodesPC
```

We will upload the PUBLIC to GIT 

### 1. Sign in to GIT. 
You don't need me for this one 

### 2. Go into the SSH Keys page 
It is a link on the sidebar
Otherwise, go into your settings page, and find the link on the side of that page 

There is SSH Keys and GPG Keys - we are doing SSH

### 3. Paste your public key
You can retrieve your public key via the following command (assuming you have completed the steps in the above section)
```
$ cat id_rsa.pub
ssh-ed25519 AAAASp1d2rM1lEsM0RALE5aaaaThoraaaaUWSwa2ySMlnePrECi0So/yc3pQmPSTZoU3g miraBell@RhodesPC
```

Paste the output and upload the key.
