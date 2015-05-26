## Creating a Secondary Index  

Secondary indexes are needed to group by on nested attributes (single-value attributes as well as multi-value attributes)

    r.db("lagrammar").table("analyzed_comments").indexCreate('category',function(item){
       return r.add(item('analysis')('category'))
    }, {multi: true})