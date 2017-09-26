# Quick Start Guide 
## Kuberlab Basics
This tutorial provides a step-by-step guide for the basic initial setup of the Kuberlab Application Management Platform. The tutorial contains information about the main features of our cloud automation product. It will help you to automate the following operations:
* Infrastructure management
* Application management
* Deployment of your applications
* Using public applications in your cloud

## Prerequisites
1. Source code account (one of Google, Github, Gitlab and Bitbucket).(Required for advance)
2. Target cluster system to run the applications on (one of AWS, GCP or local server(s)).
3. Model source code in Python or R.
4. Kuberlab account (see how to get one below).

## Kuberlab Account Creation
A Kuberlab account is needed to use the platform. Once this is created, you will be able to log into our system and configure your source and target cluster accounts to allow us to perform all cloud automation on your behalf.

Follow the procedure below to set up your Kuberlab account:
1. Go to the web page: https://go.kuberlab.io
2. From the source code account choices, pick the one that you wish to use (the choices are Google, Github, Gitlab and Bitbucket) or Press SignUP button to create Kuberlab hosted account.
![](https://github.com/kuberlab/dev.kuberlab.io/blob/master/images/login.png)
3. You are sent to the login screen for your choice (if you aren’t logged in already there). Log into your account. If you are already logged into your source account, this is then linked automatically.
4. Go to the ‘settings’ tab (click your login name at upper right, and then ‘settings’). Or, go to this link: https://go.kuberlab.io/settings/my





## Create your first kubernetes cluster

Just fork our base kubernetes cluster template to your source system that your connect previous step.
* [Google template from github](https://github.com/kuberlab/GCEClusterDemo)
* [Amazon template from github](https://github.com/kuberlab/GCEClusterDemo)
* [Google template from bitbucket](https://github.com/kuberlab/GCEClusterDemo)
* [Amazon template from bitbucket](https://github.com/kuberlab/GCEClusterDemo)

Look and fix your cloud infrastructure.  
Your clusters description in the clusters.yaml:
```
    - Account: testcluster-158807 ##Accout name from your connected Service Accounts 
                                  ##that will be use to connect to cloud provider. 
      Name: master-test ##Cluster name
      Provider: google ##Name of provicer
      Src: master-test.yaml ##Cluster resource description
```
Your cluster resource description in the {ClusterName}.yaml (master-test.yaml):
```
zone: us-east-1a #AWS or Google zone.
                #http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html
                #https://cloud.google.com/compute/docs/regions-zones/regions-zones
region: us-east-1 #AWS,Google region
master_type: m4.xlarge #Instance type. Cloud provider specific.
                #https://cloud.google.com/compute/docs/machine-types
                #https://aws.amazon.com/ec2/instance-types/
master_disk_type: gp2 #Master disk type
                #https://cloud.google.com/compute/docs/disks/
                #http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSVolumeTypes.html
master_disk_size: 16 #Disck size un GB. 16 is minimum
replication_zones: #used to run high avalability kuberenetes cluster.
                    #You can masters in different zones.
  - us-east-1a #second master
  - us-east-1a #third master ...
kuberenetes_version: stable #Wich version do you want? stable,1.6.1, etc...
storage: #optional configure external nfs. We will crate it for you.
  instance_count: 1 #numer if instance
  instance_type: m4.xlarge
  disk_type: gp2 ##
  disk_size: 16 ## GB
  storage_type: nfs-server ##Curently only nfs server is sipported
instances: #minion instance groups
  - name: test #group name
    count: 3 #number nodes(intsaces) in the group
    labels: #labels to assign kuberenetes node inside kuberenetes.
      db: "yes"
      es: "yes"
    instance_type: m4.xlarge #Instance type. Cloud provider specific.
    volumes: #Voumes description
      #
      - DeviceName: "/dev/sda1" #Mount path
        Ebs:
          DeleteOnTermination: true #Dop disk after node terminated
          VolumeSize: 50 #Size in GB
          VolumeType: gp2 #Type(aka class)
```

Now you are ready to create your cluster based on this definition:
* Open your main dashboard https://dev.kuberlab.io and choose any of you team/account; 
* Press "Add->Add project" button (blue button at bottom left corner of your screen);
* Fill all required fill and your are almost done.

Now you could start you clusters....

## Create your first kubernetes chart
Kubernetes [chart](https://github.com/kubernetes/helm/blob/master/docs/charts.md) is required to deploy application to cluster. There is three way how you can use kubernetes chart:
* Use any existing chart [catalog](https://github.com/kubernetes/helm/blob/master/docs/chart_repository.md);
* Use any existing chart from our [catalog](https://dev.kuberlab.io/catalog);
* Create you own chart.  

Following steps are required to create your own chart:
* Create repository on you source provider(github or bitbucket) that you have already contacted as source account, or use any existing one. Place [chart definition]((https://github.com/kubernetes/helm/blob/master/docs/charts.md) to this repository, you can place all files ether to the root directory or to a subfolder;
* Open your main dashboard https://dev.kuberlab.io and choose any of you team/account; 
* Press "Add->Add chart" button (blue button at bottom left corner of your screen);
* Fill all required fill and that's it.

## Create and deploy application.

"applications.yaml" file in the your project repository is a description of applications and their continues delivery lifecycle.
```
- name: wev
  charts:
    - name: demo-web-server ##chart name
      src: https://github.com/kuberlab/demo-web-server/Chart ##reference to chart source,
      ## kuberlab.io catalog or external helm chart repository
      version: "*" ##Version of chart. 
      clusters: ##List of clusters 
        - master-test
      configuration: ##Chart configuration. Take a Look at chart definition.
        values:
          Name: demo
          Component: demo-server
          ServerVersion: 1.2.0
          Replicas: 1
          CpuRequests: "25m"
          MemoryRequests: "64Mi"
          CpuLimits: "200m"
          MemoryLimits: "64Mi"
          Image:
            kuberlab.io/image:
              Name: kuberlab/demo-web-server
              CandidateTag: "*"
- name: wordpress
  charts:
    - name: wordpress
      src: https://dev.kuberlab.io/kuberlab/wordpress
      version: "*"
      clusters:
        - master-test
```
