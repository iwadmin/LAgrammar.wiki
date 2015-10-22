## Steps to follow, assuming availability of a fresh installation of Ubuntu 14.04.1.  
### Get the prerequisites in place:  
  
1. **Install the latest version of JAVA**  
```  
grammerguy@sidekick:~$ sudo apt-get install default-jdk  
```  
2. **Check if python(3.2+) is installed**  
```  
grammerguy@sidekick:~$ python3  
Python 3.4.0 (default, Apr 11 2014, 13:05:11)  
[GCC 4.8.2] on linux  
Type "help", "copyright", "credits" or "license" for more information.  
```  
If python(3.2+) is already setup, we need to install pip for python(3.2+). A way to check the same is:  
```  
grammerguy@sidekick:~$ pip3 --version  
pip 1.5.4 from /usr/lib/python3/dist-packages (python 3.4)  
```  

If it doesn't exist, we can install the same as:
```  
grammerguy@sidekick:~$ sudo apt-get install python3-pip  
```  

3. **Install rethinkdb server and python driver for rethinkdb**  
This is to install the rethinkdb server on ubuntu.  
```
grammerguy@sidekick:~$ source /etc/lsb-release && echo "deb http://download.rethinkdb.com/apt $DISTRIB_CODENAME main" | sudo tee /etc/apt/sources.list.d/rethinkdb.list  
grammerguy@sidekick:~$ wget -qO- http://download.rethinkdb.com/apt/pubkey.gpg | sudo apt-key add -  
grammerguy@sidekick:~$ sudo apt-get update  
grammerguy@sidekick:~$ sudo apt-get install rethinkdb  
```  
Next, we install the python driver for rethinkdb.  
```  
grammerguy@sidekick:~$ sudo pip3 install rethinkdb  
```  

4. **Install language-check package, which is the python wrapper for languagetool**  
Here the directory where is the package installed is specified as target here. And the installation is only for the the current user.    

```  
grammerguy@sidekick:~$ sudo pip3 install --user --target=language-check language-check  
```  

5. **Get the LanguageTool-2.2 module from git hub and replace the installed LanguageTool-2.2 with the one fetched from github.**    




