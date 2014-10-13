
#Technology
* Python 3.4.1+
  - https://www.python.org
* Nose
  - https://nose.readthedocs.org/en/latest/
* virtualenv & virtualenvwrapper
  - http://virtualenv.readthedocs.org/en/latest/#
  - http://virtualenvwrapper.readthedocs.org/en/latest/
* Vagrant
  - https://www.vagrantup.com
  - https://vagrantcloud.com/hashicorp/boxes/precise64
* VirtualBox
  - https://www.virtualbox.org
* Python IDE
  - http://www.sublimetext.com/2
  - https://www.jetbrains.com/pycharm/  (Community Edition)
* Git & Github


###Minimum necessary setup:
I believe the minimum required setup would be a virtualenv Python environment running Python 3.4.1 and associated Python Packages. 

####For Linux:
Setting up the above environment should be fairly straightforward.

####For Windows: 
Pycharm’s Community Edition seems to have the option to open a new project within a virtualenv environment. I recently downloaded Pycharm on my work pc and it seemed promising. (This will most-likely be the extent of my windows assistance)

####For Mac:
This should be fairly straightforward like the linux setup. However, I added Vagrant and Virtual Box.




###Setup Assistance using Vagrant and Virtual Box

####My Mac Setup:
On my setup, there are two areas: the virtualenv python environment running in Vagrant on a virtual box and my normal OS. They are connected via a shared folder. I write code on an IDE running outside the virtual environment. It is saved to the shared folder. Git is used for version control and runs outside the virtual environment. The code is run and tested within the virtual environment. 


Vagrant and VirtualBox provide a virtual machine to develop on. Precise64 is the image modal. 

After reading the relevant install documentation, this order of events may be helpful:
* Install Vagrant according to the documentation. 
* Install VirtualBox. 
* Download from vagrantcloud.com the box image used in the project. hashicorp/precise64
* In a terminal window:
  - follow the Vagrant init commands
  - VagrantUp & Vagrant ssh in a terminal window
  - Now inside the virtual machine, check the python version you are running by starting up python
  - follow virtualenv or virtualenvwrapper download/install docs to create an environment 
  - when instantiating a virtualenv instance, make sure to specify the python version. You may need to download the updated version.
