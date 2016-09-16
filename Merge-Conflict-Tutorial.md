# This tutorial explains what Merge Conflict is and how to resolve it. 
Before we talk about Merge Conflict, we need to know what Merge is. 

* What is **Merging** and when do I do it?

    **Merging** is integrating changes from one branch to another. After you have made changes to your isolated branch, you merge to incorporate into the main branch (typically Master). You are combining changes from other branches and the changes you have made on your branch. The result of the merge is a new commit that is placed on your current branch.

## What is Merge Conflict?
* When you want to merge a certain branch into your working branch, Git looks at the difference between commits on your branch and the commits on the other branch. If the changes on both branches are not same, git doesn't know which version to choose.
* When this happens you have to choose the version (which of the changes) to use first then try to merge again. Merge conflict does not happen as long as the changes from two branches are in different location of the same file.

## How can a Merge Conflict occur?
* If two people made changes to the same part of a file on different branches and committed then tried to merge, a “conflict” occurs because Git does not know which version to choose. Git does not let you merge until you resolve the merge conflict.

## How do we resolve Merge Conflict?
1. Understand and see what happened
2. Execute `git status` command to find out what happened. Git will tell you what _Unmerged Paths_ you have
3. 
 * **[If two people changed the same line on the same file]** - Open the file and edit (decision should be made after discussing between two people.)
 * **[If someone deleted the file you want to merge]** - Either add the file again or delete the file 
4. commit 

## What should not be done
* If there are other people working on other branches, you should not edit/add/delete the file that you have conflict on before you discuss with the person who's working on the other branch first. 

## Example of Merge Conflict and Resolving Merge Conflict
_This is a simple example of merging, we will start by changing the same line on a same file called `MergeConflictExample.txt`. We will go through it step by step._

<pre>
<b>$ git checkout branch_one</b>
Switched to branch 'branch_one'
<b>$ vim MergeConflictExample.txt</b>
<b>$ git commit -am 'Line6 changed from branch_one'</b>
[branch_one 8c7c79f] Line6 changed from branch_one
 1 file changed, 2 insertions(+)
</pre>
>On **"branch_one"** - A sentence was added on Line 6 in `MergeConflictExample.txt` and committed the change.

***

<pre>
<b>$ git checkout branch_two</b>
Switched to branch 'branch_two'
<b>$ vim MergeConflictExample.txt</b>
<b>$ git commit -am 'Line6 changed from branch_two'</b>
[branch_two 7114ac0] Line6 changed from branch_two
 1 file changed, 2 insertions(+)
</pre>
>On **"branch_two"** - A sentence was added on Line 6 in `MergeConflictExample.txt` and committed the change.

***

<pre>
<b>$ git merge branch_one</b>
Auto-merging MergeConflictExample.txt
CONFLICT (content): Merge conflict in MergeConflictExample.txt
Automatic merge failed; fix conflicts and then commit the result.
</pre>
>Attempted to merge **"branch_one"** into **"branch_two"** using `git merge` but failed - **Merge Conflict** occurred.

***

<pre>
<b>$ cat MergeConflictExample.txt</b>
# This is a simple example of Merge Conflict.
# It shows the merge conflict between branches "branch_one" and "branch_two".

# Both branches will make changes to Line 6 on the same file (MergeConflictExample.txt) which is the file you are currently looking at.

<<<<<<< HEAD
This was written from "branch_two"
=======
This was written from "branch_one"
>>>>>>> branch_one
</pre>
>Opened the file `MergeConflictExample.txt` to see where the conflict happened.
>
> "<<<<<<<" means the first line where the merge conflict started.
>
> "=======" is for a breakline. It divides the changes so you can see the difference.
>
> ">>>>>>>" means the end of the line of the merge conflict.

***

<pre>
<b>$ vim MergeConflictExample.txt</b>
<b>$ git status -s</b>
 M MergeConflictExample.txt
<b>$ git add MergeConflictExample.txt</b>
<b>$ git status -s</b>
M  MergeConflictExample.txt
<b>$ git commit</b>
[branch_two 3903606] Resolving Merge Conflict
 1 file changed, 1 insertion(+)
</pre>
>Edited the line on `MergeConflictExample.txt` on branch_two then committed

***

<pre>
<b>$ git merge branch_one</b>
Updating 3903606..6f25477
Fast-forward
 MergeConflictExample.txt | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
</pre>
>Merged again - No Conflict!
