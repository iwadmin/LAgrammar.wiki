## Lessons learnt

1. Pluck (in ReQL) = Select (in SQL)
2. Secondary Indexes are very important for optimizing reads. And some times necessary for grouping queries.   
  
### Creating a Secondary Index  

Secondary indexes are needed to group by on nested attributes (single-value attributes as well as multi-value attributes)

    r.db("lagrammar").table("analyzed_comments").indexCreate('category',function(item){
       return r.add(item('analysis')('category'))
    }, {multi: true})

### Miscellaneous Queries

Gets all the comments that has some kind of repetition  

    r.db("lagrammar").table("analyzed_comments").group({index: 'rule_id'}).ungroup().filter(function(data)      {
     return r.expr(['ENGLISH_WORD_REPEAT_RULE','REPEATED_WORD_SENTENCE_RULE','PHRASE_REPETITION']).contains(data('group'))
    }).concatMap(function(data){
      return data('reduction')
    }).distinct()

the above query needs an index  

     r.db("lagrammar").table("analyzed_comments").indexCreate("rule_id", {multi: true})

get analysis for a user  

    r.db("lagrammar").table("analyzed_comments").group({index: "category"}).filter({"user_id": 2014}).map(function(analysis){
      return {
         comment: analysis("data")
      }
    })

### Using MAP to merge two arrays/sequence  
**used to:** Find just the grammatical errors made by a user   

    var msgs  =  r.db("lagrammar")
       .table("analyzed_comments")
       .filter(function(item){
         return item("user_id").eq(727).and(item('category').contains("Grammar"));
       })
      .concatMap(r.row('msg'));
    var categories = r.db("lagrammar")
       .table("analyzed_comments")
       .filter(function(item){
         return item("user_id").eq(727).and(item('category').contains("Grammar"));
       })
       .concatMap(r.row('category'));

    r.map(msgs,categories,function(msg_text,category_text){
        return {
          category:category_text,
          msg:msg_text
        }
    }).filter(r.row("category").eq("Grammar")).group("msg").count();