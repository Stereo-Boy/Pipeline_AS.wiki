# Installation

***
### Pipeline_AS

    Github webpage: https://github.com/Stereo-Boy/Pipeline_AS (clone on desktop)
    Git command line: git clone https://github.com/Stereo-Boy/Pipeline_AS.git
### FSL v5
from [http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FslInstallation](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FslInstallation), I downloaded v5 on the Desktop (follow instructions on that webpage - use defaults). [more instructions: https://github.com/stowler/brainwhere/blob/master/docs/setupNeuroimagingEnvironment.md]

    You need to open a terminal and then to move the path to the Desktop to run: sudo python fslinstaller.py. When it asks where to install it, if you say FSL, it will create a user/local/fsl/fsl folder for installation (so I recommend to let the default). Do not worry if your FSL environment variables are not properly set because we will fix that in the bash_profile section. You may need to install xQuartz.