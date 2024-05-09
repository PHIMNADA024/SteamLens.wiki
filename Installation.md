1. Install [Git LFS](https://docs.github.com/en/repositories/working-with-files/managing-large-files/installing-git-large-file-storage) by following the steps from this page first.
   - It is required for the data file that is currently stored in Git Large File Storage.
2. Clone the repository. (Make sure that `git lfs` is installed correctly before cloning)
```
git clone https://github.com/PHIMNADA024/SteamLens.git
```
3. Go to the project directory.
```
cd SteamLens
```
4. Download the data file.
```
git lfs pull
```