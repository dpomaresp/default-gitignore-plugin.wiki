## Main configuration ##

### Private/public SSH key ###
First of all you either have to create or possess a ssh private/public key pair to configure the plugin:

* Create the private and public ssh keys

    ```
    ssh-keygen -C <user_email>
    ``` 

* Add the public key to the user you will refer to in the configuration (user's name and email)    


### Plugin configuration ###
Go into "Manage add-ons" and for the "Default .gitignore plugin" click on the "Configure" button

![image5.png](https://bitbucket.org/repo/9adydz/images/1626815922-image5.png)  

After that you will see the different parameters you can configure for the plugin:

* Default .gitignore content

    This is self explanatory

* User's name

    The user's name that will appear in the first commit (the one the plugin does to add the default .gitignore) will be done for every new repository that is created.
 
* User's email
 
    The user's email that will also appear in the first commit meta data

* SSH private key path

    Path where the private key for the specified user is located

![image6.png](https://bitbucket.org/repo/9adydz/images/4028400553-image6.png)    

## Project configuration ##

Go into a project and click into the "Settings" button

![image7.png](https://bitbucket.org/repo/9adydz/images/1779369519-image7.png)  

You will see the tab "Default gitignore plugin" which will basically let you enable and disable the plugin from a project level  

![image8.png](https://bitbucket.org/repo/9adydz/images/3202660480-image8.png)