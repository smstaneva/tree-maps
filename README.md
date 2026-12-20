# tree-maps
Set up the development environment:

- Install Git

- Install Anaconda distribution (bookmarks)


```bash
conda env list                                  # get a list of all environments, active environment is shown with *. It will display the base environment.

conda create --file environment.yml             # in the repo create new Python environment

conda env list                                  # view the new environment created

#Activate the environment and check if we are in the right environment:
conda activate testenv
conda env list

conda list                                      # check if a package is installed
```

- Install Python with Miniforge


```bash 
python --version                                # shows Python installed
conda --version                                 # shows Anaconda installed
```
No need to uninstall Anaconda. If for a research project Miniforge will be used, it can be installed, which will provide its own Python and Conda.

```bash
which -a python python3                         # show all Python installations
```
Output:


```bash
/anaconda3/bin/python                           # Python is installed as part of Anaconda  
/anaconda3/bin/python3        
/usr/bin/python3                                # Ubuntu Python; do not uninstall  
/bin/python3                                    # Ubuntu Python; do not uninstall
```

Download Miniforge file from documentation


```bash
bash ~/Downloads/Miniforge3-Linux-x86_64.sh             #run .sh file
```

Create aliases to switch between Anaconda and Miniforge:
```bash
nano ~/.bashrc
```
Remove from .bashrc file everything in the following block (incl. the lines below):
```bash
# >>> conda initialize >>>  
# <<< conda initialize <<<
```
This block is located before: 
```bash
# >>> mamba initialize >>>
```

At the bottom of the file (Ctrl +End), paste:
```bash
use_anaconda() {  
  . ~/anaconda3/etc/profile.d/conda.sh  
  echo "Using Anaconda: $(conda info --base)"  
}

use_miniforge() {  
  . ~/miniforge3/etc/profile.d/conda.sh  
  echo "Using Miniforge: $(conda info --base)"  
}
```

```bash
use_anaconda                                             # switch to anaconda
use_miniforge                                            # switch to miniforge
```
If anaconda loading shows plugin errors: 
```bash
conda update -n base -c defaults --all
```
