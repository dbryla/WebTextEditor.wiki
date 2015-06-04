Few tips for preparing database for application:<br>
Create mongodb server like described in this [document](https://github.com/dbryla/WebTextEditor/wiki/List-of-needed-dependencies-for-server-and-deploy-instructions).<br>
Login to mongo by command: **mongo**<br>
Type following commands in mongo console:<br>
> use local<br>
> db.createCollection("document")<br>


For creating sample documents run following commands:
> db.document.insert({name: "global", last_change: Date(), text: "\<p\>Lorem ipsum.\</p\>", priv: false})<br>
> db.document.insert({"name":"sample1", text: "\<p\>sampletext1\</p\>", priv: false})<br>
> db.document.insert({"name":"sample2", text: "\<p\>Sample text 2.\</p\>", priv: false})<br>
> db.document.insert({"name":"sample3", text: "\<p\>This is also sample TEXT in document sample3.\</p\>", priv: false})<br>
> db.document.insert({"name":"IMPORTANT_NOTE", text: "\<p\>ATTENTION!\</p\>", priv: false})




