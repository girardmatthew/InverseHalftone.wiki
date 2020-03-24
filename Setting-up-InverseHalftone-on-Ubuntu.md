**1st)** First connect to the internet.

**2nd)** Download InverseHalftone package and tensorflow.yml.

**3rd)** Install Virtual Box, setup Ubuntu environment, unzip InverseHalftone package into home directory. This is for ease of setting up, and not crucial but will simplify things. For instance my InverseHalftone unzip path is at:

/home/matthew/InverseHalftone

My InverseHalftone Train_mode directory (where we train a model) is at:

/home/matthew/InverseHalftone/Train_mode

Similarly my InverseHalftone Test_mode directory (where we test a pre made model) is at:

/home/matthew/InverseHalftone/Test_mode

**4th)** Install Anaconda3

a) get python 3.7 version from link: https://www.anaconda.com/distribution/#linux

b) Go to Downloads directory with the following command (or whichever directory you downloaded Anaconda3 script too):

cd Downloads

c) Run the Anaconda 3 install script you just downloaded using bash (for example the following command worked with the Anaconda3 shell script I downloaded):

$ bash Anaconda3-2019.10-Linux-x86_64.sh

**5th)** Hit yes to everything during installation.

**6th)** Type the following commands in order:

$ cd ~

$ source .bashrc

**7th)** Close terminal and open it.

**8th)** If conda was initiated type the following command. You will see (base) on your prompt if you conda installed correctly.

$ conda init

**9th)** Let’s make sure some things are installed using conda. Run the following commands.

$ conda install spyder

$ sudo apt install spyder3

$ conda install pysocks

$ conda install tensorflow

**10th)** Run the following commands to setup tensorflow environment. This also may not be needed at this point, but it’s better to make sure all modules are subsequently to the dated versions this algorithm runs in. The InverseHalftone algorithm was written before tensorflow 2 (TODO: Update code to work in newest libraries):

$ conda env create -f tensorflow.yml

$ conda activate tensorflow (will see tensorflow pop up in terminal)

**11th)** Install curl

$ sudo apt install curl

**12th)** Install pip using the following 2 commands

$ curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py

$ python3 get-pip.py

**13th)** Install modules (this should be done while tensorflow is activated) using following command.

$ python3 -m pip install --user numpy scipy matplotlib ipython jupyter pandas sympy nose tensorflow Pillow


**14th)** Open Spyder, run Train_mode/main.py (you will get this error: 

ValueError: Object arrays cannot be loaded when allow_pickle=False

**15th)** Click on traceback linking to format.py. My traceback link is:

File "/home/stupid/anaconda3/lib/python3.7/site-packages/numpy/lib/format.py"

Go to your read_array function. For instance, mine is at line 678.

def read_array(fp, allow_pickle=False, pickle_kwargs=None):

**16th)** Add the following line under the function comments I did mine at line 710. Be careful of spacing. Python uses white space to decide where functions end. Make sure spacing is inline with the rest of the function and to save:

allow_pickle = True

**17th)** Open up the following 2 files:

/home/matthew/InverseHalftone/Train_mode/main.py

/home/matthew/InverseHalftone/Test_mode/main.py

(matthew will be different for you, and should be replaced with your username)

**18th)** For main.py in Train_mode directory go to the following lines and ensure the existence and proper location of file vgg19.npy and directories input/train/ and input/val/. VERY IMPORTANT NOTE!!! -> You will need to download a copy of vgg19.npy and then place the path to it within the argument VGG19().

57 vgg19_api = VGG19("../vgg19.npy")

244 train_list = gen_list('../input/train/')

255 val_list = gen_list('../input/val/')

**19th)** For main.py in Test_mode directory go to the following lines and replace the directory username or directory with the proper location.

58 vgg19_api = VGG19("../vgg19.npy")

248 train_list = gen_list('../input/train/')

**20th)** Once you have added line allow_pickle=True to the format.py you can run the algorithm by either going to the Train_mode or Test_mode directory and using the following command:

$ python3 main.py

Or I suggest running spyder3 by typing the following command:

$ spyder3

Spyder3 will help debug any problem you may run into, and you can use import pdb and pdb.set_trace() to put breakpoints in the python script if something goes wrong. Easier to debug.

**21st)** All images must currently be 256 by 256 and uniform. To change that open up model.py in the Test_mode and Train_mode directories and adjust IMG_WIDTH and IMG_HEIGHT located at lines 8 and 9. This will have to be done to model.py in both the Test_mode and Train_mode folders.

**22nd)** Explanation of where to put training pictures.

a) The directory where you place the halftone images that you want the algorithm to learn from is at: /home/matthew/InverseHalftone/Train_mode/input/train/raw/

b) The directory where you put in the normal images before they go through a halftoning process or the sharper images is at: /home/matthew/InverseHalftone/Train_mode/input/train/target/ (That is to say we want the algorithm to take the halftone images in raw and learn how to become the normal images in target)

c) After training the model the algorithm in the Train_mode directory automatically uses that model to invert the halftone images you place in:

/home/matthew/InverseHalftone/Train_mode/input/val/raw/

And when done processing them output them to

/home/matthew/InverseHalftone/Train_mode/output/

The trained model is stored in:

home/matthew/InverseHalftone/Train_mode/model/

**23rd)** There is already a trained model in the Test_mode directory, but you can copy over the model you train by deleting the files in:

/home/matthew/InverseHalftone/Test_mode/model/

And replacing them with the trained model from:

home/matthew/InverseHalftone/Train_mode/model/

**24th)** To test your model put the halftone pictures you wish to test in: /home/matthew/InverseHalftone/Test_mode/input/raw/