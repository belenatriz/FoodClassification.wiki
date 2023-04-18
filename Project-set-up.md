# Create a venv for the project and install the requirements file 
In order to install the requirements file and having your own environment to this project, we recommend creating a virtual environment for this project.

## Installing venv
In [this](https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/) link, the instructions about installing venv are explained for windows, mac or linux environments. We recommend to use venv because it is easy to install and use. 

## Create the environment
Once that venv is installed, it is time to create the virtual env using the requirements file that you would find in the project with the following :

1. It is necessary to have the project cloned in your local. Be sure in the route that you are cloning the project is the desired one:

`git clone <repo url>`

`cd FoodClassification
`

2. Create a virtual env in the project repo. A new folder `env` is going to be generated.

`python3 -m venv env` 

3. Activate the environment that has just been created. If you have chosen another folder name, use it:

`source env/bin/activate`
Once that is activated, in the command line, the activated environment would appear:

`(env) user@user-laptop:/data/FoodClassification$ `

4. Install the requirements file with the env activated:

`pip install -r requirements.txt`

Once that is finished, the environment is ready.

In order to generate the requirements file, it is necessary to launch the following command with the environment activated:
`pip3 freeze > requirements.txt `

## Use the environment in Visual Studio Code

If you need to install Visual Studio Code, please follow the instructions described [here](https://code.visualstudio.com/docs/setup/linux).

Once that is installed, you need to add Python debugger, in order to do that, search "Python" in the extensions browser:
![image](https://user-images.githubusercontent.com/15079859/228969325-8689925d-175a-4411-ad8e-36e7e28ddc93.png)

With that extension added, you would be able to launch Python scripts and develop Python code.

You can add "Jupyter" extension as well.

In order to add the environment as Python interpreter for that project, you need to have the project opened. Then, open the `command palette` from `view > Command Palette`. There type `Python interpreter` and click in the option that is remaining:
![image](https://user-images.githubusercontent.com/15079859/228970194-2d443bd9-aac6-4ad8-b356-87e042ac472a.png)

In the environment browser, search the environment that we have just created and click it.

Now your project in Visual Studio Code is ready.


## Black formatter

In this project, we have used black formatter in order to write clean code based in some rules. In order to add this formatter in your visual code, you need to:
1. Open settings in `File > Preferences -> Settings`
2. Once that is opened, search for `formatter` and click on `formatter on save`
![image](https://user-images.githubusercontent.com/15079859/228974227-c7d182c3-193d-40fe-92dd-0ab6e75afb6d.png)

3. Let's add the formatter that we want to use, type in the settings browser `python formatting provider` and select `black`
![image](https://user-images.githubusercontent.com/15079859/228974406-a43ed414-51ba-4d57-a889-8f411b49b6f2.png)

With that, the file correctly formatted, it is supposedly to be done when the file is saved. If not, you can format the current document that you are working one clicking on the right button and clicking "formatting document"

Now, when you write or update python code, you would have warnings if the code format is not correct.








