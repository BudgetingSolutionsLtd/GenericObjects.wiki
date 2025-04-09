# GenericObjects Wiki

Welcome to the GenericObjects repository. This is to streamline Planning Analytics dev by providing a ready-to-use collection of reusable tools and processes.


# Purpose

Pre-built objects that save time and effort.

# Key Features


# How to Use

## Generate key pair

This uses the git-bash command line terminal.  

Download git-bash from: [https://git-scm.com/downloads](https://git-scm.com/downloads)  

and use the following command to generate the public and private keys:  

`ssh-keygen -t ecdsa -b 521 -C “[your_email@example.com](mailto:your_email@example.com)”`  

Unless otherwise specified, these will be output into c:/users/_username_/.ssh/  

Notepad or similar text editor should be used to open these files. The public key will be ssh.txt.pub and the private key will be ssh.txt. Keep these in a password manager as they are your access credentials for the repository.

Send your public key only to James Paine and you will be given access to the repository.

## Connect PA to github

First, right click on the database that you want to import the objects to, go to Remote repository operations>Update model from repository.
 
![image](https://github.com/user-attachments/assets/bf42c5d4-7736-4f7f-99db-67c4ebdde513)

You will then be prompted to input your authentication details. The GitHub repository url for generic model objects is [git@github.com:BudgetingSolutionsLtd/GenericObjects/](git@github.com:BudgetingSolutionsLtd/GenericObjects/)

Enter your key pair.

![image](https://github.com/user-attachments/assets/28c29b8a-ac3f-4187-9f58-68b060df5cc4)

There is no passphrase.  
  
The production version of the repository will be stored in the `main` branch.  

Click `Update` and you will be shown the update plan. 

![image](https://github.com/user-attachments/assets/814f114f-38b1-4574-94cc-12d68e43379c)

Click `Execute` to import the objects.  

![image](https://github.com/user-attachments/assets/2a368348-b1c6-498c-92b0-f009f1591836)


## PAaaS environment details

## Run initialisation processes

## Snippets
  
The snippets are stored in the model_upload folder for transportation. They can be downloaded from `model_upload\}repo\Snippets`.  


# General Principles 

# How to Contribute
