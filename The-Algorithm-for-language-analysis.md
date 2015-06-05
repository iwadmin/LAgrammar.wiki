### Definitions of various types of comments:  
  * Gibberish comment: A comment is considered to be gibberish if and only if, when checked with the gibberish-detector, we get a positive result. Additionally, we check the comment with LauguageTool's grammar checker and it is established to be a gibberish comment if and only if there is a spelling mistake.  

  * Repeated comment: A comment is considered to be a repeated comment if and only if the user has made the same comment on the same activity.  

  * Copied comment: A comment is considered to be a copied comment, if and only if the user has made a comment which is the same as that made by another user on the same activity.    

  * Plagiarized comment: A comment is considered to be a plagiarized comment if and only if the comment is found to be reproduced from a web resource.  

  * Incorrect comment: When a comment is checked with LanguageTool's grammar checker, if there is no error as pointed out by the results of the checking process, we consider the comment to be an incorrect comment.

  * Good comment: A comment which is not copied from another user's comment, not repeated on the same activity(commentable_type), not plagiarized from the web, not gibberish and when checked with the LanguageTool's grammar checker turns out to be grammatically correct, is considered to be a good comment.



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