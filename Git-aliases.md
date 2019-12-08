Here is the list of the useful git aliases, which give the possibilities easily to: add/update/remove the framework.
You can add these shortcuts to your **[.gitconfig](https://gist.github.com/VirtualMaestro/6c204b658322906bdf84471f635c1748)** file (under the [alias] block).
### Work with submodules (framework)
_subst = "!f() { git submodule status --recursive;}; f"_

_suba = "!f() { git submodule add $1 $2; git submodule update --init --recursive;}; f"_

_subu = "!f() { git submodule sync; git submodule update;}; f"_

_subur = "!f() { git submodule sync; git submodule update --remote --merge --recursive --force;}; f"_

_suburc = "!f() { git submodule sync; git submodule update --remote --merge --recursive --force; git commit -m "Submodules updated";}; f"_

_subrm = "!f() { git submodule deinit -f $1; git rm -f $1; git commit -m 'Removed submodule'; rm -rf .git/modules/$1;}; f"_

_subrea = "!f() { git subrm $2; git suba $1 $2;}; f"_

_submaster = "!f() { git submodule foreach --recursive 'git cou master';}; f"_

## Optional
### Branching
_co = "!f() { git checkout $1;}; f"_

_cou = "!f() { git checkout $1; git pull; git subur;}; f"_

_con = "!f() { git checkout -b $1; git track;}; f"_

_rbr = "!f() { git push origin :$1; git branch -D $1;}; f"_

_br = "!f() { git branch;}; f"_

### Working with tags
_ptag = "!f() { git push --tags;}; f"_

_ctag = "!f() { git tag -a $1 -m "$1";}; f"_

_cptag = "!f() { git ctag $1; git ptag;}; f"_

_rtag = "!f() { git fetch --prune origin '+refs/tags/*:refs/tags/*'; git push origin --delete $1; git fetch --prune origin '+refs/tags/*:refs/tags/*';}; f"_	

### Other
_st = "!f() { git status;}; f"_

_rst = "!f() { git remote show origin;}; f"_

_pu = "!f() { git push origin HEAD;}; f"_

_addup = "!f() { git remote add upstream $1; git remote -v;}; f"_

_updfork = "!f() { git fetch upstream; git checkout master; git merge upstream/master;}; f"_

_upd = "!f() { git pull -r; git submodule update;}; f"_

_upds = "!f() { git stash save; git pull -r; git stash pop; git status;}; f"_

_track = "!f() { git push -u origin HEAD;}; f"_
