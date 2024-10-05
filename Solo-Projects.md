> [!NOTE]
> temp notes while working on the feature
- Comments have optional `parentComment` if they are in response to a particular comment
- when comments are deleted, they are not actually deleted, so not to affect children comments (if any), the commentText would just change to something like `[deleted]` (probably just add a isDeleted flag, to distinguish actual comment and deleted comment)
