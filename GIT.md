#### Local Git
```git
git config
    git config --global user.name
    git config --global user.email
git init <dir-name>
git status
git add 
    git add --patch, provide an interface in which you can select files to be added.
git commit
git log
git diff
    git diff --stat
    git diff --word-diff
    git diff --check, avoiding whitespace
```

---------------------
#### Remote git

```git
git remote
    git remote --verbose
git push
    git push origin master
    git push --set-upstream, set remote default branch
    git push --all,          push all branch and tags
    git push --force,        disable some checks when push
git clone
    git clone git@github.com:Incarnation-p-lee/libds.git
    git clone --bare, create a repository for hosting on a server.
    git clone --mirror,
    git clone --depth, followed by a positive integer, create a shallow clone
    git clone --recurse-submodules, initialize all git submodules.
git pull
    git pull --rebase, pull a branch and rebasing commit.
git fetch
git branch
git branch [start point]
    git branch --track, combined with a start point and set upstream.
    git branch --delete
git checkout
    git checkout [branch], change current branch
    git checkout --force
git push
    git push --set-upstream
    git push --delete origin [branch]
    git push origin :[branch]
    git push --force, rewrite history on a remote branch
git merge
    git merge [branch]
git commit
    git commit --message ""
    git commit --sign-off
git rm
    git rm -n(--dry-run), simulate run without any actually action.
git reset
    git reset --hard, rest both the staging and the working directory to previous commit.
    git reset --mixed, default option, reset the staging but not working directory.
git clean
    git clean, remove untracked file.
    git clean --force, 
    git clean -n (--dry-run)
    git clean -d, working on directory
    git clean --force -X, remove only ignored files from working directory.
git stash
    git stash, stash all uncommitted changes
    git stash save, default, create a temporary commit with a prepopulated commit message and return branch to the state before this commit was made.
    git stash list,
    git stash pop, pop the changes from the last git stash save into current directory.
    git stash clear, clear all previously stashed changes
git update-index
    git update-index --assume-unchanged [file], ignore any changes on files.
    git update-index --no-assume-unchanged [files]. Stop assume no changes on specific files.
git ls-files
    git ls-files -v, list all assumed-unchanged files.
```

-------------------

#### Git History

```git
git log
    git log --author "name",
    git log --after "Date"
    git log --grep '',
    git log -n (--max-count)
    git log --reverse
    git log --before
    git log --merges
    git log --format=email
    git log --oneline
    git log --graph --decorate
    git shortlog, only show commit log in one line.
git show
    git show, default to show what changed in a single commit.
    git show, default last commit
git blame
    git blame, show the commit of who and date on echo line.
    git blame --data=short
    git blame --show-email (-e), show email address of author.
git bisect
    git bisect, locate the commit cause one regression.
    git bisect workflow
        git bisect start, mark in no branch status
	git bisect bad, mark current is bad, then git checkout to certain version
        git bisect good, mark current is good.
        ……
        git bisect reset, end the bisect
        git bisect run <command>
```

---------------------

### Git Advanced Branch

```git
git merge
    git merge [branch]
    git merge --delete, delete the branch after merge
    git merge --ff-only, ensure a merger commit is never created
    git merge --no-ff
    git merge --strategy (-s) = recursive.
    git merge --strategy-option (-X) = patience
        Recursive, Merge one branch into another and detect renames automatically.
        Octopus, merge multiple branches at once but fails on a merge conflict.
        Ours, perform normal merge but ignore all the changes from the incoming branch
        Subtree, detect whether the tree structure are a different level and adjust them if need.
git tag
    git tag [tag name]
        git tag --list (-l)
        git tag --force (-f)
        git tag --delete (-d)
        git push --tags
        git describe --tags
git cherry-pick
    git cherry-pick, cherry-pick a commit from branch
    git cherry-pick --edit, prompt for a commit before committing.
    git cherry-pick -x, append a line to cherry-pick commit for which version cherry-picked from.
    git cherry-pick --sign-off
    git cherry-pick --continue
    git cherry-pick --abort
git revert
    git revert, reverting a previous commit
    git revert --signoff (-s)
git cherry
    git cherry --verbose [branch], list all commit not in current branch.
```

-----------------

#### Rewriting History and Disaster Recovery

```git
git reflog
    git reflog, list all changes including history rewrite
git rebase
    git rebase, commit on top of another branch.
    git rebase --interactive, rebasing interactively
git filter-branch
    git filter-branch, rewriting the entire history of a branch
        Remove one or more file though history.
    git filter-branch --prune-empty, discard any now-empty commits
    git filter-branch --index-filter, rewrite the index of each commit, given a command to run on each commit.
    git filter-branch --all, runs on all branch
    git filter-branch --force, performs a second filter-branch on the same branch
    git filter-branch --env-filter, change environment variables to change the metadata for each commit.
    git filter-branch --tree-filter, lets you rewrite the contents of the working directory tree.
```

------------------------------
#### Advanced Git

```git
git config
    git config, setting the configuration for git user.
    git config --global, use the ~/.gitconfig in you $HOME directory
    git config --system, use the /etc/gitconfig
    git config --local, use .git/config in current branch.
    git config --file, take one file specified.
    git config color.ui auto, colored text in git output.
    git config push.default simple, branches are pushsed to their upstream branch.
    git config --global core.excludesfile ~/.gitignore, apply ~/.gitignore to all repository.
    git config help.autocorrect 1
    git config alias.x 'git log'
git remote prune origin
    git remote prune origin, prune the remote branches.
    git config --global fetch.prune 1, perform remote prune when git fetch/pull occurs.
git submodule
    git submodule add https://xxxx.git, add a repository as a sub module of current branch.
    git submodule --quiet (-q)
    git submodule --force 
    git submodule --depth, pass to git clone for submodule.
    git submodule status
    git submodule update -init, update and initialize all submodule
    git submodule foreach <cmd>, running command in all submodule
```

------------------
#### Hosting Git Repository

```git
git init
    git init --bare, initialize a local repository in a server host.
git clone
    git clone --mirror, host a new git repository that a mirror of an existed one.
git daemon
    git daemon, sharing a repository with other users on the some network
git instaweb
    git instaweb, display a repository in a browser
    git instaweb --httpd=webrick
```

--------------------------

#### Git Build Local Server
```shell
adduser git
mkdir /xxx/xxx/xxx/xxx.git, and cd to that dir.
git init --bare .
git clone git@server-hostname:/xxx/xxx/xxx/xxx.git
add *.bin
git commit
git push origin master:master
git clone git@server-hostname:/xxx/xxx/xxx/xxx.git
git remote update
git merge origin/master
```

---------------------------

#### Git SendEmail

```shell
# Use msmtp as smtpserver
git config sendmail.smtpserver=/usr/local/bin/msmtp
vi ~/.msmtprc
############ START ###############
account outlook
	
host smtp-mail.outlook.com
from incarnation.p.lee@live.cn
user incarnation.p.lee@live.cn

# host smtp.sina.com
# from incarnationplee@sina.com
# user incarnationplee@sina.com
	
password xxxxxxxx
port 587
auth login
tls on
tls_certcheck off
tls_trust_file

# tls_trust_file /etc/ssl/certs/ca-certificates.crt
# tls off
	
account default: outlook
	
logfile ~/.msmtp.log
########### END ################
```

------------------------------


