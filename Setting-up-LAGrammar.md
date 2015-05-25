LAGrammar is a basic modification of LanguageTool. It is integrated with rethinkDB, where are the comments and their analyses stored. LanguageTool being written in JAVA, a python wrapper is used to provide an interface to the LanguageTool api. This python wrapper, language-check can be downloaded from, [language-check](https://pypi.python.org/pypi/language-check), albeit for a stand-alone use. It is used by a script, to use the api exposed by language-check. 

**Pre-requisites:**  
1. Python version 3.2+  
2. Java 6.0+  
3. rethinkDB server [rethinkDB server](http://rethinkdb.com/docs/install/) and its python driver [python driver for rethinkdb](http://rethinkdb.com/docs/install-drivers/python/)  

**For MAC OS X**  
pip3 install pycurl  
pip3 install HTMLParser  

**Putting it all together:**  
1. Once the above pre-requisites are in place, the repo LAGrammar has to be checked out and saved in the dist-packages folder for the python installation. Ideally, (as per my ubuntu setup), it resides in /usr/locale/lib/python3.4/dist-packages.  
2. The folder "LAGrammar" has to be renamed to "language_check-0.7.1-py3.4.egg" and the subfolder, "source" to "language_check".  
4. Create a folder **grammarcheck** in your home directory and copy the python script files **test.py**, **processor.py** and **plagiarismChecker.py** to **grammarcheck** folder.  
5. Execute the **test.py** script.  
6. It will ask for a user_name and a comment in the same order. Upon entering the values, LanguageTool will check for errors and as an output, it will print the analysis as well as the analysis of all of the comments made by the user in the past.  




   