Here is the list of the useful git aliases, which give the possibilities easily to: add/update/remove the framework.
You can add these shortcuts to your **.gitconfig** file (under the [alias] block).
### Work with submodules (framework)
_subst = "!f() { git submodule status --recursive;}; f"_

_suba = "!f() { git submodule add  ; git submodule update --init --recursive;}; f"_

_subu = "!f() { git submodule sync; git submodule update;}; f"_

_subur = "!f() { git submodule sync; git submodule update --remote --merge --recursive --force;}; f"_

_suburc = "!f() { git submodule sync; git submodule update --remote --merge --recursive --force; git commit -m "Submodules updated";}; f"_

_subrm = "!f() { git submodule deinit -f ; git rm -f ; git commit -m 'Removed submodule'; rm -rf .git/modules/;}; f"_

## Optional
### Branching
_co = "!f() { git checkout ;}; f"_

_cou = "!f() { git checkout ; git subur;}; f"_

_con = "!f() { git checkout -b ; git track;}; f"_

_rbr = "!f() { git push origin :; git branch -D ;}; f"_

_br = "!f() { git branch;}; f"_

### Working with tags
_ptag = "!f() { git push --tags;}; f"_

_ctag = "!f() { git tag -a  -m "";}; f"_

_cptag = "!f() { git ctag ; git ptag;}; f"_

_rtag = "!f() { git fetch --prune origin '+refs/tags/*:refs/tags/*'; git push origin --delete ; git fetch --prune origin '+refs/tags/*:refs/tags/*';}; f"_	

### Other
_st = "!f() { git status;}; f"_

_pu = "!f() { git push origin HEAD;}; f"_

_addup = "!f() { git remote add upstream ; git remote -v;}; f"_

_updfork = "!f() { git fetch upstream; git checkout master; git merge upstream/master;}; f"_
