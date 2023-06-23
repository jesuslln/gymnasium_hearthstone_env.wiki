# Stable baselines installation
You might encounter an error _(num classes bigger than obs space)_ when using the environment with large amounts of steps.


The easiest way to make this work is to install stable baselines, and then change the file _preprocesing.py_ with the one provided in the repository.

## Finding your instalation of Stable Baselines 3
Then to find your packages you can use the following code.

`import site`
`print(''.join(site.getsitepackages()))`


This code will retrieve you two lines. In the second one you will find the stable baselines package.

_C:\Users\my_user\anaconda3\envs\env_gym-hearthstone_

_C:\Users\my_user\anaconda3\envs\env_gym-hearthstone\lib\site-packages_

You have to go inside the folder named ./common and change the preprocessing.py file. 

The full path will be something like:

_C:\Users\my_user\anaconda3\envs\env_gym-hearthstone\Lib\site-packages\stable_baselines3\common_


If you are interested in looking at them the changes are in the _preprocess_obs() function_.

You can see the original code [here](https://github.com/DLR-RM/stable-baselines3/blob/master/stable_baselines3/common/preprocessing.py)