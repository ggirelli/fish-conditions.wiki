1. Install OligoArrayAux if not already available. To check if the software is already available run `command -v melt.pl` or `melt.pl --version`. The first will give no output if the software is not installed, and the second will show the version of the currently installed software, if any. OligoArrayAux is available [here](http://unafold.rna.albany.edu/OligoArrayAux.php).
2. Install GNU parallel if not already available. To check if the software is already available run `command -v parallel` or `parallel --version`. The first will give no output if the software is not installed, and the second will show the version of the currently installed software, if any. GNU parallel is available [here](https://www.gnu.org/software/parallel/).
3. Install datamash if not already available. To check if the software is already available run `command -v datamash` or `datamash --version`. The first will give no output if the software is not installed, and the second will show the version of the currently installed software, if any. Datamash is available [here](https://www.gnu.org/software/datamash/).
4. Download `fish-conditions` repository and submodules.

```
git clone https://github.com/ggirelli/fish-conditions
cd fish-conditions
git submodule init
git submodule update
```

5. Test the installation with `./test/test.sh` from within the main code folder (e.g., `fish-conditions`).

#### For Mac users

Homebrew package manager is needed to install required software. To install homebrew, check out [this page](https://brew.sh/).

If not yet available, please install `gnu-getopt`, `parallel`, `datamash` and `python3` as follows:

```
brew install gnu-getopt
brew link --force gnu-getopt

brew install parallel
brew link --force parallel

brew install datamash

brew install python3
```

### Requirements

- GNU `parallel`: tested with versions `20141022`, `20161222` and `20171022` on Ubuntu 16.04 and 17.10; with version `20171022` on macOS 10.12.6.
- OligoArrayAux, tested with version 3.8.