git init
git status
git add . | filename (staging)
git commit -m "Message"
git log
git checkout <id>
    - used to change current commit
    - used to change current branch

git checkout main (Return to head.)
git revert <id of the commits to be reverted>
    For mutiple ids:
    git revert --no-commit <oldest>^..<newest>
    git commit -m "Reverted multiple commits in one commit"

git reset <id>

git branch <name>
    - when creating.
    - run without name to get the list of branches.
    - m <name> (Rename branch)
git branch -D <name of branch>
    -delete a branch
git checkout -b <name of new branch>

git merge <name of the branch to get the changes>
    - NOTE! You should be in branch where you will apply the changes.
    - git merge --strategy-option ours feature-branch
        - Keep your branch changes (HEAD)
    - git merge --strategy-option theirs feature-branch
        - Keep incoming branch changes

    - git checkout --ours index.html     # keep master version
    - git checkout --theirs index.html   # keep feature-branch version



git diff <file name> <file name>