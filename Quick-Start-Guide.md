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