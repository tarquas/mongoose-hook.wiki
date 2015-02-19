[12:06:14] Alex: We can call this article: "Low level mongo/mongose hooks"
[12:07:24] Taras Mtv: $elemMatch
[12:05:57] Taras Mtv: Model.update(...)
[12:06:45] Taras Mtv: var newDoc = new Model({ field: value });
[12:06:55] Taras Mtv: newDoc.save(...);
[12:07:52] Taras Mtv: Model.find(...).exec(...)
[12:09:14] Taras Mtv: newDoc.field = newValue;
[12:10:07] Taras Mtv: Schema.pre('save', ...)
[12:10:23] Taras Mtv: post
[12:10:43] Taras Mtv: Model.update(...)
[12:11:06] Taras Mtv: Model.update({ field: newValue }, ...)
