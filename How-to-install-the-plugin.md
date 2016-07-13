## Clone the repository ##

* Run "git clone git clone https://bitbucket.org/despadina/default-gitignore-plugin.git" in the command line

* If you want to get an official released version, run "git checkout tags/<release_version>"  

## Build the code ##

Run "mvn clean install" to generate the jar file  

## Install the plugin into your bitbucket server ##

* Go into bitbucket and navigate to the administration section

    ![image1.png](https://bitbucket.org/repo/9adydz/images/2232438116-image1.png)  
 
 
* Go to "Manage add-ons"

    ![image2.png](https://bitbucket.org/repo/9adydz/images/3374165631-image2.png)  
 
* Click on "Upload add-on"

    ![image3.png](https://bitbucket.org/repo/9adydz/images/865588571-image3.png)

    Look for the target folder that was generated after building the code and you will find the jar file that you have to upload to install the plugin.

* Double check the plugin was installed succesfully

    Once the plugin is uploaded and installed, you should see it "Default .gitignore plugin" in the list of plugins and it should be enabled.  
    ![image4.png](https://bitbucket.org/repo/9adydz/images/515391677-image4.png)

