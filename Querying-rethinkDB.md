## Creating a Secondary Index  
r.db("lagrammar").table("analyzed_comments").indexCreate('category',function(item){
   return r.add(item('analysis')('category'))
}, {multi: true})