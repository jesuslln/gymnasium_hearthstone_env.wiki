# Stable baselines installation
Stable baselines is not up to date with gymnasium. It still uses gym (An old version). But no worries, to apply stable baselines we have uploaded the library with the necessary changes. The changes to be up to date with gymnasium involve the calls and imports in all the project. There is also one function that can give errors with the observation space.


The easiest way to make this work is to install stable baselines, and then change the project with the code provided in the repository. If you have installed the requirements already, you should now get them installed.


Then to find your packages you can use the following code.

`import site`
`print(''.join(site.getsitepackages()))`


This code will retrieve you two lines. In the second one you will find the stable baselines package.

_C:\Users\my_user\anaconda3\envs\env_gym-hearthstone_

_C:\Users\my_user\anaconda3\envs\env_gym-hearthstone\lib\site-packages_


And finally, you just need to change the stable baselines folder for the one provided.