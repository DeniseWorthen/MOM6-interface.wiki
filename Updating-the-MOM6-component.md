Because the MOM6 component in ufs-s2s-model consists of multiple submodules, creating a branch for development work can be tricky. The following steps will show how Jane can create a branch of MOM6-interface which will use a feature branch of her MOM6 fork. Note: Experience has shown that is usually best to first create the MOM6-interface branch separately and then update the ufs-s2s-model fork to use it rather than trying to create the MOM6-interface branch directly in the ufs-s2s-model fork.

1. Jane checks out her MOM6-interface into a _WORK_ area and creates a branch which will contain her update to the MOM6 repo.
```
git clone git@github.com:JaneDoe/MOM6-interface.git WORK
git submodule update --init --recursive
git checkout -b feature/mom6_interface_with_updatedMOM6
```

2. Jane then adds her branch of her MOM6 repository, fetches it, and points to her update branch.
```
cd src/MOM6
git remote add JD git@github.com:JaneDoe/MOM6.git
git fetch JD
git checkout feature/updatedMOM6

3. Jane now needs to sync the submodules for the new MOM6 branch within the MOM6-interface:
```
?? required or only at mom6-interface level?? git submodule sync
cd ../../
git submodule sync
```

git add src/MOM6




