### Pipeline_AS

    Github webpage: https://github.com/Stereo-Boy/Pipeline_AS (clone on desktop)
    Git command line: git clone https://github.com/Stereo-Boy/Pipeline_AS.git
### FSL v5
* Get the fslinstaller.py from [http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FslInstallation](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FslInstallation)
* Open a terminal, move the path to the function and run: sudo python fslinstaller.py. When it asks where to install it, leave the default (user/local/fsl/). You may need to install xQuartz.
* If after installation, you do not have FSL configuration infos inyour /etc/bashrc, i run this in a terminal:

    `editDate=’/bin/date +%Y%m%d’`

    `editTime=$(date +%k%M)`

    ` sudo tee -a /etc/bashrc >/dev/null <<EOF`

    `#------------------------------------------`

    `# on ${editDate} at ${editTime}, $USER  `

    `# added some FSL setup:`

    `FSLDIR=/usr/local/fsl`

    `PATH=\${FSLDIR}/bin:\${PATH}`
    `export FSLDIR PATH`
    `. \${FSLDIR}/etc/fslconf/fsl.sh`

    `#------------------------------------------`

    `EOF`

    `cat /etc/bashrc`

    