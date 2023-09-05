# Requirements
You will need to use [scipion3](https://scipion-em.github.io/docs/docs/scipion-modes/how-to-install.html) to install and run these protocols.

Some third party softwares are installed automatically by Scipion.

***

# Installation steps
To install the plugin, you have two options:

* **Stable version (Currently not available)**

    Through the plugin manager GUI by launching Scipion and following `Others -> Plugin Manager`, or by running command:

    `scipion3 installp -p scipion-chem`

* **Developer's version**

    1. **Download repository**:

        `git clone https://github.com/scipion-chem/scipion-chem.git`

    2. **Switch to the desired branch (master or devel)**:

        **This step is not needed if you want to use `devel` branch, as it is the default branch.**

        To change to the desired branch, run:
        ```
        cd scipion-chem
        git checkout desired-branch
        ```
        Where `desired-branch` is the name of the branch you want to use. scipion-chem is constantly under development. If you want a relatively older and more stable version, use `master` branch. If you want the latest changes and developments, use `devel` branch (default).

    3. **Install**:

        `scipion3 installp -p /path/to/scipion-chem --devel`

        Remember to substitute `/path/to/scipion-chem` with the path to your `scipion-chem` directory.