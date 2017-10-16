This tutorial will show how to add GitHub repository [https://github.com/lsheiba/TensorFlow-Programs-and-Tutorials](https://github.com/lsheiba/TensorFlow-Programs-and-Tutorials) to the existing project environment. This will make it accessible inside the project environment by all development and deployment tools.

![image alt text](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/addgit/image_0.png)

What we need to do is to add a new storage volume to the project environment. To do that, first

we need to go to the SOURCES page.

 ![image alt text](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/addgit/image_1.png)

On the SOURCES page select ADD new Volume

![image alt text](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/addgit/image_2.png)

Fill the for defining your new volume. Then select the TYPE of the volume

![image alt text](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/addgit/image_3.png)

Select GIT from the list of available storage types

![image alt text](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/addgit/image_4.png)

Type the URL of the repository to add and select ADD button

![image alt text](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/addgit/image_5.png)

In the Volumes list, you can see your new volume "myrepo"

![image alt text](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/addgit/image_6.png)

We added GIT repository to the volumes accessible by the execution environment. To be able to use "myrepo" volume from Jupyter notebooks we need to add it to the Jupyter configuration. 

Open the menu in the right corner of the page. Select Edit.

 ![image alt text](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/addgit/image_7.png)

On the model configuration page  select "Configuration"

![image alt text](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/addgit/image_8.png)

In the Jupyter TAB and select "Advanced"

![image alt text](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/addgit/image_9.png)

Select ADD volume

![image alt text](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/addgit/image_10.png)

Select "myrepo" from the list of available volumes. Jupyter environment configured to have /notebooks as root folder. Type volume mount path related to /notebooks folder - “/notebooks/myrepo”. Select APPLY. And save the changes to the project environment.

![image alt text](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/addgit/image_11.png)

Select Jupyter tab to go to the Jupyter environment. The changes we just made require the reloading of the environment. It may take several seconds to re-start Jupyter. 

![image alt text](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/addgit/image_12.png)

We can see "myrepo" folder and can open it

![image alt text](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/addgit/image_13.png)

The contents of "myrepo" folder have all the files from GitHub repository TensorFlow-Programs-and-Tutorials. The GitHub repository was successfully added to the project environment.

It is very important to remember that GIT volume currently is not persistent. The changes you made in the files will exist while Jupyter environment is not re-loaded. This may happen if you add another volume to Jupyter or disable the model. To make your changes persistent move your file to the root of the environment or another persistent volume. 

![image alt text](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/addgit/image_14.png)

