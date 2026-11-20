# # Listing, Creating, and Deleting Tags

+   To list all tags, type:
+   
+   git tag

+   To tag a commit $commit (which defaults to HEAD) with the name $name, use a command of the form:
+   
+   git tag [options] $name [$commit]

+   To delete the tags with names $name..., use a command of the form:
+   
+   git tag -d $name...

+   Some commonly-used options include:

| Option | Description |
|---|---|
| -a | make an unsigned annotated tag |

+   To create an annotated tag version-1.0 for the most recent commit on the master branch, type:
+   
+   git tag -a version-1.0 master

+   To delete the tag version-1.0, type:
+   
+   git tag -d version-1.0