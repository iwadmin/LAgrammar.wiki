### pseudo code  

    after getting the comment from DB
    if not Gibberish
      1.  if not plagiarised
         comment is not plagiarised
       else
         comment might be copied from the web or from another user
     
      2. do language analysis
    else
      comment is Gibberish

### How do we find Gibberish comments

We use this open source python library called [gibberish-detector] (https://github.com/rrenaud/Gibberish-Detector) by [Rob Renaud] (https://github.com/rrenaud)