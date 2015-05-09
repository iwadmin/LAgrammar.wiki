The python script that does grammar-check for comments will connect to rails to get the comments:  
1. The parameters which would be passed, while the API call is made, can be one or more of the following:  
    * **created_datetime_range**, the datetime range(passed as a list of two strings, or as two strings), so that the python script receives comments only in a particular range. If no range is provided then all of the comments are to retrieved.  
2. Based on datetime range, the details we need to retrieve from the comments table are:  
    * **the commented content**  
    * **date-time** when was the comment created  
    * user details, including **user_id**  
    * commentable details, including **commentable_id, commentable_type**  
    * Additionally, the above details would be bundled in a json form.

3.   
    