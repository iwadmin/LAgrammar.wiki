### Some definitions:  
* Gibberish comment: A comment is considered to be gibberish if and only if, when checked with the gibberish-detector, we get a positive result. Additionally, we check the comment with LauguageTool's grammar checker and it is established to be a gibberish comment if and only if there is a spelling mistake. 

* Plagiarized comment: A comment is considered to be a plagiarized comment if and only if either it is copied by a user from another user's comments on the same commentable or it is reproduced from a web resource.  

### pseudo code  

    after getting the comment from DB
    if not Gibberish
      1.  if not plagiarized
         comment is not plagiarized
       else
         comment might be copied from the web or from another user
     
      2. do language analysis
    else
      comment is Gibberish

### How do we find Gibberish comments

We use this open source python library called [gibberish-detector] (https://github.com/rrenaud/Gibberish-Detector) by [Rob Renaud] (https://github.com/rrenaud)