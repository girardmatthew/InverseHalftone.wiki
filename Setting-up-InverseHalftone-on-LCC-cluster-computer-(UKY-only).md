# Setting up InverseHalftone on LCC cluster computer

**1st**) E-mail LCC for account. Ask Dr. Lau to help setup.

**2nd**) Setup training session for better training, and refer to https://docs.ccs.uky.edu/ for information about the cluster.

**3rd**) YAY!!! Now you have an account, you've learned that if you're trying to access the cluster off campus you need to use Cisco to sign into the University of Kentucky VPN, you've downloaded Putty and WinSCP and you've also figured out how to sign on to lcc.uky.edu at port 22 with both Putty and WinSCP. If you haven't please refer to the following webpages for further instruction (or ask the helpful assistants who maintain the LCC to assist):

https://www.ssh.com/ssh/putty/windows
https://winscp.net/eng/docs/guides
https://www.uky.edu/its/phone-internet-services/connecting-vpn

**4th**) On your home computer setup a directory for transferring the downloaded InverseHalftone algorithm.

**5th**) On putty navigate to the project space on the LCC cluster. For example, mine is located at: 

/project/dllau_uksr/

**6th**) Make directory for your user id, for instance:

/project/dllau_uksr/mbgi222

**7th**) Go to that directory, for instance:

$ cd /project/dllau_uksr/mbgi222

8th) Make a directory for anaconda and your experiments. I made 4 directories for 4 experiments, and 1 directory for anaconda using the following commands.

$ mkdir myconda
$ mkdir InverseHalftoneExp1
$ mkdir InverseHalftoneExp2
$ mkdir InverseHalftoneExp3
$ mkdir InverseHalftoneExp4

**9th**) Go into the myconda directory, for example:

$ cd /project/dllau_uksr/mbgi222/myconda

**10th**) Double check the available modules on the cluster using the following command:

$ module avail

**11th**) You should see a ccs/Miniconda3 module near the top of the list of /opt/ohpc/pub/modulefiles. If not a different version of anaconda will suffice, and you can contact the folks at LCC for suggestions.

**12th**) Miniconda or some version of anaconda should be available. From **within your myconda directory** input the following commands:

$ module load ccs/Miniconda3

$ conda config --add channels defaults

$ conda config --add channels bioconda

$ conda config --add channels conda-forge

**13th**) You should have a home directory. If you don't know what that is then you must have skipped the 2nd step. Your home directory will look something like:

/home/mbgi222

Go to that home directory using the following command:

$cd /home/mbgi222

Then make experiment directories like so:

$ mkdir Experiment1

$ mkdir Experiment2

$ mkdir Experiment3

$ mkdir Experiment4

Then go into each directory and link to their respective directory, for instance:

$cd /home/mbgi222/Experiment1

$ln -s /project/dllau_uksr/mbgi222/myconda .conda

$ln -s /project/dllau_uksr/mbgi222/InverseHalftoneExp1 .InverseHalftoneExp1

$cd /home/mbgi222/Experiment1

$ln -s /project/dllau_uksr/mbgi222/myconda .conda

$ln -s /project/dllau_uksr/mbgi222/InverseHalftoneExp2 .InverseHalftoneExp2

$cd /home/mbgi222/Experiment3

$ln -s /project/dllau_uksr/mbgi222/myconda .conda

$ln -s /project/dllau_uksr/mbgi222/InverseHalftoneExp2 .InverseHalftoneExp3

$cd /home/mbgi222/Experiment4

$ln -s /project/dllau_uksr/mbgi222/myconda .conda

$ln -s /project/dllau_uksr/mbgi222/InverseHalftoneExp2 .InverseHalftoneExp4

The only difference will be you will use the directories you just created in the 8th step.

**14th**) Move the InverseHalftone algorithm setup from [here](https://github.com/GirardMatthew23/InverseHalftone/wiki/Setting-up-InverseHalftone-on-Virtual-Box) into your transferring directory you were supposed to setup in the 4th step.

**15th**) If you're unsure how to use WinSCP then you skipped the 3rd step. You'll need to know how to use that. Boot up WinSCP, sign on to your LCC account at lcc.uky.edu on port 22 after signing in to the UKY vpn using Cisco, on your PC side navigate to your InverseHalftone transferring folder, and on the cluster side navigate to your project experiments (i.e. /project/dllau_uksr/mbgi222/InverseHalftoneExp1, /project/dllau_uksr/mbgi222/InverseHalftoneExp1, etc). 

**16th**) After moving your experiments onto the cluster you will have to redo steps 9-24 from [here](https://github.com/GirardMatthew23/InverseHalftone/wiki/Setting-up-InverseHalftone-on-Virtual-Box).

**17th**) Move the tensorflow.yml into each experiment directory using WinSCP (i.e. /home/mbgi222/Experiment1, /home/mbgi222/Experiment2, etc).

**18th**) Add a submit.sh file into the appropriate experiment directory. Update them appropriately for the directory. For example, if you're running Experiment1 for InverseHalftoneExp1 use the following at the bottom:

python3 /home/mbgi222/Experiment1/.InverseHalftoneExp1/Test_mode/main.py

If you're running Experiment2 for InverseHalftoneExp2 use the following at the bottom:

python3 /home/mbgi222/Experiment2/.InverseHalftoneExp2/Test_mode/main.py

I've included a sample submit.sh file.

**19th**) Use sinfo command to find an idle node update the following lines in submit.sh appropriately, for example:

$ sinfo

I see that CAS48M192_M has an idle node so I update the following in submit.sh

SBATCH --time 120:00:00     # Time limit for the job (REQUIRED) 

and

SBATCH --nodes=1        # Number of nodes to allocate

and

SBATCH --partition=CAS48M192_M     # Partition/queue to run the job in. (REQUIRED)

and

SBATCH -A col_dllau_uksr  # Project allocation account name (REQUIRED)

and 

SBATCH --mail-user your.name@uky.edu   # Where email is sent to (optional)

For time, 120:00:00 is 5 days or 5*24=120 which is within the time limit for the node CAS48M192_M. For ntasks that is the number of cores available to the available node you found using sinfo which CAS48M192_M has 48 cores available.

Note: you can tell this by the first number in the name CAS**48**M192_M.

All of this information should have been learned in the 2nd step. The included submit.sh file should act as a guide.

**19th**) Go to the Experiment you want to run, for example:

$ cd Experiment1

**20th**) After insuring that it is properly linked to the correct project experiment, that you've placed the updated submit.sh file in the folder and there is a tensorflow.yml file in the folder from steps 17 and 18. Use the following command:

$ sbatch submit.sh

**21st**) An err file and output file should print to the directory. For example, I just ran an experiment and the following files were printed to my directory:

slurm-250701.out
slurm-250701.err

slurm-250701.out is the program output such as epoch status and any debug info you add. slurm-250701.err is the error output you will use to debug.

**22nd**) Your model, graph and output for each experiment should go to the directory you setup. For experiment 1 the following 3 folders are generated in my home experiment directories:

/home/mbgi222/Experiment1/graph
/home/mbgi222/Experiment1/model
/home/mbgi222/Experiment1/output

The validated pictures will be in /home/mbgi222/Experiment1/output and the model will be in /home/mbgi222/Experiment1/model. You can move the model into your experiment Test_mode directories after training.








