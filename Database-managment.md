Few tips for preparing database for application:<br>
Create mongodb server like described in this [document](https://github.com/dbryla/WebTextEditor/wiki/List-of-needed-dependencies-for-server-and-deploy-instructions).<br>
Login to mongo by command: **mongo**<br>
Type following commands in mongo console:<br>
> use local<br>
> db.createCollection("document")<br>
> db.document.insert({name: "global", last_change: Date(), text: "\<p\>Lorem ipsum.\</p\>"})<br>
> db.document.insert({"name":"sample1"})<br>
> db.document.insert({"name":"sample2"})<br>
> db.document.insert({"name":"sample3"})<br>
> db.document.insert({"name":"IMPORTANT_NOTE"})

In case of restart default document value - use this command:<br>
> db.document.update({"_id" : ObjectId("551347a1489f70f38ddb5126")}, {"text": "\<p\>Lorem ipsum.\</p\>", "name": "global"});





