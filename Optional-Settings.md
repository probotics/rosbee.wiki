### Automatically sourcing your workspace
If you are only using one ROS workspace it might be useful to add the 'source .../../setup.bash' to your ~/.bashrc file. This way you no longer have manually enter the command when opening a new terminal. This can be done in the following way (replace {YOUR_WORKSPACE_LOCATION} with a valid address eg ~/catkin_ws):
```console
   $ echo 'source {YOUR_WORKSPACE_LOCATION}/devel/setup.bash' >> ~/.bashrc
```
If needed this addition can be reverted:

1  Open the bashrc file in a text editor:
```console
   $ gedit ~/.bashrc
```
2  Comment the added line by adding a '#' to the start of the line eg:
```console
   # source {YOUR_WORKSPACE_LOCATION}/devel/setup.bash
```
3  Save the file.
