A new version of fish-conditions has been release, and you want to update your installation to it. How to do it? There are two ways to achieve that, and they are explained below.

### Easy way

Just delete the `fish-conditions` folder and re-install it following the instructions from the [Setup](Setup) page!

### Less easy way

```bash
cd fish-conditions
git pull
./test/test.sh
```

If the test fails at any point, the issue is probably with the `oligo-melting` submodule. Here is how to fix it!

```bash
cd fish-conditions
cd lib/oligo_melting
git stash
git pull
cd ../..
./test/test.sh
```