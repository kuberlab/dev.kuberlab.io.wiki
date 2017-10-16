# Quick Start Guide

## Kuberlab Basics

This tutorial provides a step-by-step guide for the basic initial setup of the Kuberlab Application Management Platform. The tutorial contains information about the main features of our cloud automation product. It will help you to automate the following operations:

* Infrastructure management

* Application management

* Deployment of your applications

* Using public applications in your cloud

## Prerequisites

1. Source code account (one of Google, Github, Gitlab and Bitbucket).

2. Target cluster system to run the applications on (one of AWS, GCP or local server(s)).

3. Model source code in Python or R.

4. Kuberlab account (see how to get one below).

## Kuberlab Account Creation

A Kuberlab account is needed to use the platform. Once this is created, you will be able to log into our system and configure your source and target cluster accounts to allow us to perform all cloud automation on your behalf.

Follow the procedure below to set up your Kuberlab account:

1. Go to the web page: [https://go.kuberlab.io](https://dev.kuberlab.io)

2. From the source code account choices, pick the one that you wish to use (the choices are Email, Google, Github, Gitlab and Bitbucket). ![](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/login.png)

3. You are sent to the login screen for your choice (if you aren’t logged in already there). Log into your account. If you are already logged into your source account, this is then linked automatically.

4. Go to the ‘settings’ tab (click your login name at upper right, and then ‘settings’). Or, go to this link: [https://go.kuberlab.io/settings/my](https://go.kuberlab.io/settings/my). ![](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/image_1.png)

5. Under ‘Services’, configure your source system that contains your application source. ![](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/image_2.png)

6. Under ‘Service Accounts’, configure your cloud where you will run your cluster. Currently, Google Cloud, AWS, and local Kubernetes clusters are supported.

![](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/image_3.png)

## Infrastructure

Before you can do anything with an application, you need to create an Infrastructure for your project. 

1. From the main tab (click ‘Kuberlab’ at the top left), click the button "Create new infrastructure".

![](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/image_4.png)

2. Provide the link to your repository, and the name of the branch, and click ‘save’.

![](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/image_5.png)

Your project is now created.![](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/image_6.png)

## Add a Cluster

To run your application, you first need to add a cluster to your project. Before you do this, make sure that your Service Account has been added.

1. Go to the ‘Clusters’ tab under your project, and click ‘Add Cluster’. You need to name your cluster, choose the Service Account that the cluster will run in (AWS, GCP etc), and provide a file name – this will be a YAML file describing the cluster that gets added to your repository along with another file called ‘clusters.yaml’ that contains a list of clusters that you added. ![](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/image_7.png) ![](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/image_8.png)

2. Once the cluster is added, it needs to be started. Click on the 3 vertical dots to the right of the cluster status, and under actions, click ‘start’. If the cluster starts successfully, the status will change to ‘Running’. ![](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/image_9.png)

3. If the cluster does not start, check the log under ‘Tasks’. The logs are named by cluster name, and the latest is at the top. Click the ‘+’ to expand the log.

4. Typical cluster failure issues (for AWS) are with incompatibilities in the VPC, ELB or EC2 instance. If starting the cluster fails, the platform does not remove the instances it created, and these need to be deleted before the next start attempt is made. In order, depending on the stage the previous unsuccessful start run reached, you need to terminate the EC2 instance, delete the ELB and delete the VPC. Then try starting the cluster again.

5. Another potential failure issue is not being allowed to create the cluster in the region specified. In this case, click on the cluster, and change the region specification in the clusters.yaml file. Press ‘save’.

# Amazon zone where the cluster is deployed.

zone: us-east-1a  ## change to us-east-1b

## Configure the Default Storage

Under the Storage tab, click on the cluster description under "Account / Master IP". This opens up a form to configure the default storage. Enter ‘default’ for the ‘Name’ and ‘Ident’ fields, click the box for ‘Default’, and for the ‘Server’, enter the NFS DNS Name from the cluster start log found under the ‘Tasks’ tab. The entry should look like the lines below, and the highlighted portion is the part that goes for the ‘Server’ entry. Default storage is automatically configured for AWS. For private clusters, it needs to be created using the IP address of the storage.
```
2017-09-11T21:14:05Z     [INFO]    === NFS ===
2017-09-11T21:14:05Z     [INFO]    NFS DNS Name: fs-c1630b88.efs.us-east-1.amazonaws.com
```

**Create and Deploy the Application**

A Kubernetes [chart](https://github.com/kubernetes/helm/blob/master/docs/charts.md) is required to deploy an application to a cluster. If you know how to create your own chart, you can do this, and add the chart by clicking ‘Create First Chart’ on the main KuberLab screen.

The easier way to create and deploy an application is to use the chart from an existing application in the KuberLab catalog, and then modify it for your own. You can create an application by adding a proje from the main KuberLab screen, under the ‘Projects’ tab. Click "Create new project".

![](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/image_10.png)

1. Select an application from the recommended list. You can also select one from the Catalog (link on top tab). The ‘tensorflow’ application is a good one to select if you don’t know what to use. Hit ‘next’.

2. Choose your cluster on this screen, hit ‘next’.

3. Name your application (or use the default already entered). Hit ‘next’.

4. Choose the versions you want for your applications. Or use the defaults. Hit ‘next’.

5. Check the resulting application file and hit ‘install’.

Now you see your application configuration screens, that you can modify to configure your application. The configuration can be accessed by clicking on the three dots at the top right of the application screen, and clicking on ‘Edit’.