The python script that does grammar-check for comments will connect to rails to get the comments:  
1. The parameters which would be passed, while the API call is made, can be one or more of the following:  
    * **created_datetime_range**, the range in datetime(passed as string), so that the script can get comments only in that datetime range. If no range is provided then all of the comments are to retrieved.  
    
 
2. Based on date-time, the details we need to retrieve from the comments table are:  
    * **the commented content**  
    * **date-time** when was the comment created  
    * user details, including **user_id**  
    * commentable details, **commentable_id, commentable_type**  
    * Additionally, 
    