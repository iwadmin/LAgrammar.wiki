LAGrammar is a basic modification of LanguageTool. It is integrated with rethinkDB, where are the comments and their analyses stored. LanguageTool being written in JAVA, a python wrapper is used to provide an interface to the LanguageTool api. This python wrapper, language-check can be downloaded from, [language-check](https://pypi.python.org/pypi/language-check), albeit for a stand-alone use. It is used by a script, to use the api exposed by language-check. 

**Pre-requisites:**  
1. Python version 3.2+  
2. Java 6.0+  
3. rethinkDB server [rethinkDB server](http://rethinkdb.com/docs/install/) and its python driver [python driver for rethinkdb](http://rethinkdb.com/docs/install-drivers/python/)  

**Putting it all together:**  
1. Once the above pre-requisites are in place, the repo LAGrammar has to be checked out and saved in the dist-packages folder for the python installation. Ideally, (as per my ubuntu setup), it resides in /usr/locale/lib/python3.4/dist-packages . **whereis python** should work if the folder needs to be found out.  
2. Create a folder **grammarcheck** in your home directory and copy the python script files **test.py** and **processor.py** to **grammarcheck** folder.
3. Execute the **test.py** script by the following command:  
python3 test.py
4. It will ask for a user_name and a comment in the same order. Upon entering the values, LanguageTool will check for errors and as an output, it will print the analysis as well as the analysis of all of the comments made by the user in the past.



   