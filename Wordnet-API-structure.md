This wiki depicts the structure of API that exposes various wordnet methods and functions, at the same time provides an abstraction, facilitating the process of looking up various words in the English language and their related words like synonyms, antonyms, entailments, etc.
 
# Looking up words related to a specified word having the specified relation(s)  
   
### API endpoint
>/v1/wordnet/_**word**_/_**relations_to_look_for**_/_**group_by**_  

1. **word** is the specified word. Wordnet supports common word usages like 'use up', 'give in', etc. Hence such usages, involving spaces should be transformed into a single string, with each space replace by an underscore. For example, the usage 'use up' should instead be looked up by specifying the value of the parameter **word** as 'use_up'.  
  
2. **relations_to_look_for** specifies the relations which are to be used for looking up the related words. Multiple relations are specified by using the underscore character as the concatenating character. For example, to look for all of the synonyms and antonyms of a particular word, we need to specify the value of **relations_to_look_for** as 'synonyms_antonyms'. If we want to find all of the related words, we specify the value of **relations_to_look_for** as 'all'.  The various relations available as of now are: 'synonym', 'antonym', 'entailment'(this relation gives us a list of words(verbs) which are entailments of the specified word), 'dform'(this relation gives us the derivations of the specified word obtained through lexical modifications), 'hypernym'(this relation gives us words with broader meanings than the specified word), 'hyponym'(this relation gives us words with coarser meanings), 'pmeronym', 'pholonym', 'smeronym' and 'sholonym'.  
  
3. **group_by** is used to specify the grouping clause. The two options available as of now are, a) group_by_definition which groups the related words by the definitions, and b) group_by_relation which groups the related words by the relations used for looking up the words.  
Examples:  
    1. The endpoint,  

    > v1/wordnet/dive/synonym_dform/group_by_definition/  
    
    gives us the following output      
          {
            "a cheap disreputable nightclub or dance hall": {    
              "synonym": [    
                  "honkytonk",     
                  "dive"]},   
          "drop steeply": {    
              "synonym": [    
                  "plunge",   
                  "plunk",   
                  "dive"]},   
          "someone who works underwater": {  
            "dform": [  
                "diver"]}, 
        "plunge into water": {  
            "dform": [  
                "dive"],   
            "synonym": [  
                "dive"]}, 
        "a steep nose-down descent by an aircraft": {  
            "synonym": [  
                "nose_dive",   
                "nosedive",   
                "dive"]},   
        "a distinguished female operatic singer; a female operatic star": {  
            "synonym": [  
                "prima_donna",   
                "diva"]},   
        "someone who dives (into water)": {  
            "dform": [  
                "diver"]},   
        "swim under water": {   
            "synonym": [  
                "dive"]},   
        "a headlong plunge into water": {  
            "dform": [  
                "diving",   
                "dive" ],   
            "synonym": [  
                  "diving",   
                  "dive"]}}      


    2. The endpoint,  

    > v1/wordnet/dive/synonym_antonym/group_by_relation/  
    
    gives us the following output      
    {  
      "synonym": {  
          "a cheap disreputable nightclub or dance hall": [  
              "honkytonk",   
              "dive"  
          ],   
          "drop steeply": [  
              "plunge",   
              "plunk",   
              "dive"  
          ],   
          "plunge into water": [  
              "dive"  
          ],   
          "a steep nose-down descent by an aircraft": [  
              "nose_dive",   
              "nosedive",   
              "dive"  
          ],   
          "a distinguished female operatic singer; a female operatic star": [  
              "prima_donna",   
              "diva"  
          ],   
          "swim under water": [  
              "dive"  
          ],   
          "a headlong plunge into water": [  
              "diving",   
              "dive"  
          ]  
      }  
    }  

### Constructing the url  
  The above mentioned endpoint is to be used with the host that is serving the API. Currently one such instance is served by nginx server running on an Ubuntu machine at 192.168.2.35. Hence the url of the two examples would be  
> http://192.168.2.35/v1/wordnet/dive/synonym_antonym/group_by_relation/  
and  
> http://192.168.2.35/v1/wordnet/dive/synonym_dform/group_by_definition/  
  
In general, the url should look something like   
>http://192.168.2.35/v1/wordnet/_**word**_/_**relations_to_look_for**_/_**group_by**_  
  
  
## Looking up the similarities between two specified words having 