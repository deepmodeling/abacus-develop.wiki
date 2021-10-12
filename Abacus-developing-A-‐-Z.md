This article acts as an index for you - whether you are a newcomer to coding, or you are an experienced expert in quantum chemistry - to start contributing to the ABACUS program.

This article acts as an index for you - whether you are a newcomer to coding, or you are an experienced expert in quantum chemistry - to start contributing to the ABACUS program.

We've prepared some must-reads of the related topics below:
- Linux
- Git & GitHub
- Visual Studio Code
- C++

# For Beginners
This is the easiest process to start developing ABACUS. You can follow this workflow to start your first Pull-Request for the beginning of your ABACUS journey.

## Github
* ABACUS begins with repository: https://github.com/abacusmodeling/abacus-develop.git
* You can register your own account in Github.com and then folk the repository.
* The most active folk repository is https://github.com/deepmodeling/abacus-develop.git
* You can easily download ABACUS code using command line in Linux:

        git clone https://github.com/deepmodeling/abacus-develop.git

* there are many branch in ABACUS repository, the main branch in deepmodeling/abacus-develop is develop, only mature function would be accepted in develop branch. If you want to develop a new function based on ABACUS code, you should create a new branch to update your immature code.
    * The method to clone target branch such as develop

            git clone -b develop https://github.com/deepmodeling/abacus-develop.git
    * The command to create your new branch in your folk ABACUS repository

            git branch -v
            git push $yourrepository now-Branch:new-Branch