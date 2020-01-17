
Because the MOM6 component in ufs-s2s-model consists of multiple submodules, creating a branch for development work can be tricky. Experience has shown that is usually best to first create the MOM6-interface branch separately and then update the ufs-s2s-model fork to use it rather than trying to create the MOM6-interface branch directly in the ufs-s2s-model fork. The following steps will show how Jane can create a branch of MOM6-interface which will use a feature branch of her MOM6 fork and then use it in her fork of ufs-s2s-model.

## Creating a MOM6-interface branch

1. Jane first makes sure her fork of MOM6-interface is up-to-date with the NOAA-EMC repository. Then she checks out her MOM6-interface into a _WORK_ area and creates a branch which will contain her update to the MOM6 repo.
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
```

3. Jane now needs to return to the top of _WORK_ directory, sync the submodules for the new MOM6 branch within the MOM6-interface and edit the .gitmodules to point to her fork of MOM6:
```
cd ../../
git submodule sync

[submodule "src/MOM6"]
        path = src/MOM6
        url = https://github.com/JaneDoe/MOM6
[submodule "src/mkmf"]
        path = src/mkmf
        url = https://github.com/NOAA-EMC/mkmf
```

5. A git status will now show that both .gitmodules and src/MOM6 have changed. Committing the result should result in the mom6_interface_with_updatedMOM6 branch in Jane's MOM6-interface fork pointing to her feature/updatedMOM6 branch in the MOM6 submodule.
```
git add src/MOM6
git add .gitmodules
git push --set-upstream origin feature/mom6_interface_with_updatedMOM6
```

## Updating ufs-s2s-model to use a new MOM6-interface branch

2. After cloning her fork of the ufs-s2s-model into a working area _WORK_, Jane creates a branch of ufs-s2s-model which will contain her branch for the MOM6-interface which contains her updated MOM6 branch. 
```
git clone git@github.com:JaneDoe/ufs-s2s-model.git WORK
cd WORK
git submodule update --init --recursive
git checkout -b feature/s2s_with_updatedMOM6
```

3. Jane Doe then needs to pull her MOM6-interface fork into her cloned ufs-s2s repository:
```
 cd MOM6
 git remote add JD https://github.com/JaneDoe/CICE5.git
 git fetch JD
 git checkout -b bugfix/CICEbugfix
```
then update the ~/WORK/.gitmodules to point to her fork of CICE5 where her bugfix branch resides:
```
[submodule "CICE_SRC"]
        path = CICE_SRC
        url = https://github.com/JaneDoe/CICE5.git
        branch = develop
```
And then sync the submodules at the top of the UFS-S2S checkout:
```
cd ~/WORK
git submodule sync
```
4. At this point, git status will reveal that both .gitmodules and CICE_SRC have been modified:
```
	modified:   .gitmodules
	modified:   CICE_SRC (new commits)
```
Committing these changes should result in a new branch in Jane Doe's UFS-S2S-model fork which points to her bugfix branch of CICE in her CICE fork. Note: At this point, it is often a good idea to double-check the hashes and even do a test checkout to ensure that the bugfix/s2s_with_CICEbugfix clones correctly.

2. After cloning her fork of the ufs-s2s-model into a working area _WORK_, Jane creates a branch of ufs-s2s-model which will contain her bugfix branch for the CICE component. 
```
git clone git@github.com:JaneDoe/ufs-s2s-model.git WORK
cd WORK
git submodule update --init --recursive
git checkout -b bugfix/s2s_with_CICEbugfix
```

3. Jane Doe then needs to pull her fork of CICE5 into her cloned UFS-S2S repository:
```
 cd CICE_SRC
 git remote add JD https://github.com/JaneDoe/CICE5.git
 git fetch JD
 git checkout -b bugfix/CICEbugfix
```
then update the ~/WORK/.gitmodules to point to her fork of CICE5 where her bugfix branch resides:
```
[submodule "CICE_SRC"]
        path = CICE_SRC
        url = https://github.com/JaneDoe/CICE5.git
        branch = develop
```
And then sync the submodules at the top of the UFS-S2S checkout:
```
cd ~/WORK
git submodule sync
```
4. At this point, git status will reveal that both .gitmodules and CICE_SRC have been modified:
```
	modified:   .gitmodules
	modified:   CICE_SRC (new commits)
```
Committing these changes should result in a new branch in Jane Doe's UFS-S2S-model fork which points to her bugfix branch of CICE in her CICE fork. Note: At this point, it is often a good idea to double-check the hashes and even do a test checkout to ensure that the bugfix/s2s_with_CICEbugfix clones correctly.

2. After cloning her fork of the ufs-s2s-model into a working area _WORK_, Jane creates a branch of ufs-s2s-model which will contain her bugfix branch for the CICE component. 
```
git clone git@github.com:JaneDoe/ufs-s2s-model.git WORK
cd WORK
git submodule update --init --recursive
git checkout -b bugfix/s2s_with_CICEbugfix
```

3. Jane Doe then needs to pull her fork of CICE5 into her cloned UFS-S2S repository:
```
 cd CICE_SRC
 git remote add JD https://github.com/JaneDoe/CICE5.git
 git fetch JD
 git checkout -b bugfix/CICEbugfix
```
then update the ~/WORK/.gitmodules to point to her fork of CICE5 where her bugfix branch resides:
```
[submodule "CICE_SRC"]
        path = CICE_SRC
        url = https://github.com/JaneDoe/CICE5.git
        branch = develop
```
And then sync the submodules at the top of the UFS-S2S checkout:
```
cd ~/WORK
git submodule sync
```
4. At this point, git status will reveal that both .gitmodules and CICE_SRC have been modified:
```
	modified:   .gitmodules
	modified:   CICE_SRC (new commits)
```
Committing these changes should result in a new branch in Jane Doe's UFS-S2S-model fork which points to her bugfix branch of CICE in her CICE fork. Note: At this point, it is often a good idea to double-check the hashes and even do a test checkout to ensure that the bugfix/s2s_with_CICEbugfix clones correctly.