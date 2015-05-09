The python script that does grammar-check for comments will connect to rails to get the comments' details:  
  
1. The parameters to be passed, while the API call is made, can be one or more of the following:  
  
    1. **created_datetime_range**, the datetime range(passed as a list of two strings, or as two strings), so that the python script receives comments only in a particular range. If no range is provided then all of the comments are to retrieved.  
   
2. Based on datetime range, the details we need to retrieve from the comments table are:  
    1. **the content** of the comment  
    2. **date-time** when was the comment created  
    3. user details, including **user_id**  
    4. commentable details, including **commentable_id, commentable_type**  
    5. Additionally, the above details would be bundled in a json form.  

3. 