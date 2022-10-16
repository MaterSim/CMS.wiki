Stampede2 is one of the Texas Advanced Computing Center (TACC), the University of Texas at Austin's flagship supercomputers. Stampede2 entered full production in the Fall of 2017 as an 18-petaflop national resource that builds on the successes of the original Stampede system it replaces. The first phase of the Stampede2 rollout featured the second generation of processors based on Intel's Many Integrated Core (MIC) architecture. Stampede2's 4,200 Knights Landing (KNL) nodes represent a radical break with the first-generation Knights Corner (KNC) MIC coprocessor. Unlike the legacy KNC, a Stampede2 KNL is not a coprocessor: each 68-core KNL is a stand-alone, self-booting processor that is the sole processor in its node. Phase 2 added to Stampede2 a total of 1,736 Intel Xeon Skylake (SKX) nodes. The final phase of Stampede2 features the replacement of 448 KNL nodes with 224 Ice Lake nodes. You may find useful information about Stapede2 in [[Stampede2 User Guide](https://portal.tacc.utexas.edu/user-guides/stampede2)]

## **1. Logging into Stampede2**

### **Create an account** 

You will first need to create an ACCESS portal account here: [ACCESS User Registration](https://identity.access-ci.org/new-user). If you already have an XSEDE or ACCESS account, please do not create another one. Select the “ACCESS CI (XSEDE)” identity provider to log on using your existing XSEDE/ACCESS account.

..
...
...



## **2. Using Stampede2**

Stampede2 nodes run Red Hat Enterprise Linux 7. Regardless of your research workflow, you'll need to master Linux basics and a Linux-based text editor _(e.g. emacs, nano, gedit, or vi/vim)_ to use the system properly.

### *Configuring your account*

The default login shell for your user account is Bash. To determine your current login shell, execute:

>  `$ echo $SHELL`

If you'd like to change your login shell to _csh, sh, tcsh,_ or _zsh,_ submit a ticket through the [TACC User Portal](http://portal.tacc.utexas.edu/). The "chsh" ("change shell") command will not work on TACC systems.




