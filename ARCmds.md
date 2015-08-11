####Create
```
<variable> = <Entity>.new
<varible>.<column> = "whatever"
t.save
```
```
<Entity>.create(<column>: "  ",)
```
####Read
```
<Entity>.all
<Entity>.first
<Entity>.last
<Entity>.find(<id>,<id>)
<Entity>.count
<Entity>.order(:<column>)
<Entity>.limit(10) - only bring back 10 records
<Entity>.where(column: "value")
<Entity>.first

Blog.find(1).comments => returns an array of comments
```

####Update
```
t = <Entity>.find(<id>)
t.<column> = "asdasd"
t.save
```
```
t = <Entity>.find(<id>)
t.attributes = { <column1>: "asdasd",
                 <column2>: "qwereqwe" }
t.save
```
```
t = <Entity>.find(<id>)
t.update(  <column1>: "asdasd",
           <column2>: "qwereqwe" )
```


####Delete
```
<Entity>.find(<id).distroy
```
```
<Entity>.distroy_all
```