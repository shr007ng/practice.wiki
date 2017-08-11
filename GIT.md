Main points to bear in mind while using git :
1. Please put aside knowledge of SVN to a corner in mind, git is very much different.
2. Git local repository consists of three "trees" maintained by git. the first one is your Working Directory which holds the actual files. the second one is the Index which acts as a staging area and finally the HEAD which points to the last commit you've made. -- http://rogerdudler.github.io/git-guide/
	Conclusion : We have a stagging area , a local repository and main github repository
	
3. Git has three main states that your files can reside in: committed, modified, and staged. Ex : We have a file 'dummy.txt' :
	a. Edit dummy.txt -- State is modified
	b. Add it to stag -- State is staged
	c. Commit it to local git repository -- State is committed
	d. push it to github repository -- Checkin done succefully
	
	Note : Steps b and c can be done together.
	
4. For one repository (project) only one url is used, be it branch or tag or master. We just switch to a branch or tag or master based on our need.
	git checkout master , git checkout branch_name
	
5. Before doing any checkin please take updates from github repository. 
	git pull
	
6. To checkin code to github repository we need to first commit to local repository and then push it to github repository.
	git commit -a -m "comments" (adding to stagging and committing to local repository) ,
	git push 
	Note : if push on branch doesn't work , execute below command : git config --global push.default matching

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Basic commands :
1. Checkout git project to local (it always takes master) :
	git clone <git_url> 


2. Commit to staging + local repository :
	git commit -a -m "comments"

3.  Uploads all local commits to github repository :
	git push 

4.  Taking update from github :
	git pull

5. Check the status of git folder : 
	git status

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
	
Branching and merging :
1. Create a branch "testbranch" and switch to it : 
	git checkout -b testbranch 
	It is shorthand of two commands "git branch testbranch" and "git checkout testbranch"

2. Switching to other branch or master : 
	git checkout master

3. Merging from branch to master :
	a. First switch to master (if you are on branch) : git checkout master
	b. Update local repository to github master : git pull
	c. Merge branch to master :   git merge tepository : git push

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Tagging commands :
1. Listing the available tags : 
    git tag

2. If you’re only interested in looking at the 1.8.5 series (search)
    git tag -l "tagname*"

3. Creating an annotated tag in Git.The easiest way is to specify -a when you run the tag command :
    git tag -a tagname -m "comments"

4. You can see the tag data along with the commit that was tagged by using the git show command:
    git show tagname

5. To tag specific commit assume "commit_version", you specify the commit checksum (or part of it) at the end of the command:
    git tag -a tagname commit_version

6. By default, the git push command doesn’t transfer tags to remote servers. You will have to explicitly push tags to a shared server after you have created them :
    git push origin tagname

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Creating branch from master:
1. Switch to master : 
	git checkout master

2. Check all the branch present for the project : 
	git branch

3. Create branch and Switch to branch :
	git checkout -b branch_name

5. Push the branch to github main repository : 
	git push origin branch_name
	
Creating Tag from branch :
1. Switch to branch for which tag to be created : 
	git checkout branch_name

2. Check all the tags present for the project : 
	git tag

3. Create tag :
	git tag -a tag_name -m "comments"

4. Switch to tag :
	git checkout tag_name

5. Push the release to github main repository : 
	git push origin tag_name
	
Creating branch from tag:
1. Switch to tag for which branch to be created : 
	git checkout tag_name

2. Check all the branch present for the project : 
	git branch

3. Create branch and Switch to branch :
	git checkout -b branch_name

5. Push the branch to github main repository : 
	git push origin branch_name