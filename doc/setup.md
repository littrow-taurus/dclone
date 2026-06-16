# Setup  

## Setup environment  
Let's initiate a set of environment variables useful for the project:  
```bash  
export _git_root="$(realpath 'path/to/git')"
echo ${_git_root}
export _project_root="$(realpath '${_git_root}/dclone')"
echo ${_project_root}
export _git_email="your email here"
echo ${_git_email}
export _git_name="your name here"
echo ${_git_name}
```  
When the setup has been done once, it could be more convenient to put commands from above in a setup environment file `${_project_root}/setup-environment.sh`. Then call:  
```bash  
source "path/to/git/dclone/setup-environment.sh"
```

## Setup Git project  
```bash  
cd ${_git_root}
git clone https://github.com/littrow-taurus/backups.git
cd dclone
git config core.autocrlf true
git config user.email "${_git_email}"
git config user.name "${_git_name}"
git config list
```  