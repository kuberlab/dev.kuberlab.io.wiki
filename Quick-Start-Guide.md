# Quick Start Guide

## Kuberlab Basics

This tutorial provides a step-by-step guide of the basics of the Kuberlab.io cloud management platform. This tutorial contains base information about main features of our cloud automation platform. It will help you to automate of following operations:
* Infrastructure managment
* Application management
* Deployment you applications
* Using public application in your cloud

## Prerequisites

First of all you need login to our system and configure your account to allow us to perform all cloud automation on behalf of you.

* Open https://dev.kuberlab.io
* Login using provided type of accounts
* Open your account settings page https://dev.kuberlab.io/settings/my
* Configure you source system that you using for store you application description(kubernetes charts) and description of your cloud of infructructure. Setting->YourName->Services->Add Service
* Configure access to your google cloud or amazon cloud. Please look [...] for instruction how to setup your google cloud(please don't forget to enable cloud engine api) and [...] to work on amazon. Setting->YourName->Service Accounts->Add Account

Well now your account is done. Also you can create new organization and invite your friends and coworkers to it.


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
name: "master-test" ##Cluster Name
zone: asia-east1-a ##Zone where your cluster will be up
instances:
  - name: front ##Instance group name
    count: 1 ##Number of instance on that group
    labels:##Labels that will be set on each instance
           ##from this group inside kubernetes cluster
      type: front
      class: fast1
    instance_type: n1-standard-2 ##Instance type. 
                                 ##See documentation of your cluster provider.
    volumes: ##Volumes that will be attached to the instances.
             ##See documentation of your cluster provider.
      - boot: true
        autoDelete: true
        initializeParams:
          diskSizeGb: "16"
  - name: db
    count: 1
    labels:
      type: db
      test: ok3
    instance_type: n1-standard-2
    volumes:
      - boot: true
        autoDelete: true
        initializeParams:
          diskSizeGb: "32"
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
