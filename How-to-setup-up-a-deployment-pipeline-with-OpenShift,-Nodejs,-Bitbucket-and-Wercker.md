# How to setup up a deployment pipeline with OpenShift, Nodejs, Bitbucket and Wercker

> WARNING : I wrote this as a guide for myself when working with this particular stack. Was tired of scouring my pocket articles each time i had to deploy a new project.

## Assumptions

1. You know what you are doing.
2. You have an Openshift, Bitbucket and Wercker Account

## Step 1 

Put your source code on Bitbucket (This should be straight foward). 
> I'd suggest starting with a barebones nodejs cartridge, cloning the Openshift repo and pushing it to bitbucket first before putting in your custom code.

## Step 2 
Grant wercker access to the repo you would like built by creating a new application.( Again, pretty straight foward ).

## Step 3
Add a `wercker.yml` file to the root of your project that configures how wercker will work with your project.Since we are working with nodejs, you could look at the [javascript getting started guide](http://devcenter.wercker.com/quickstarts/building/javascript.html).

For brevity's sake, here's the sample `wercker.yml` file i always use as of the last commit timestamp of this wiki.

```yaml

# This references the default nodejs container from
# the Docker Hub: https://registry.hub.docker.com/_/node/
# If you want Nodesource's container you would reference nodesource/node
# Read more about containers on our dev center
# http://devcenter.wercker.com/docs/containers/index.html
box: node
# This is the build pipeline. Pipelines are the core of wercker
# Read more about pipelines on our dev center
# http://devcenter.wercker.com/docs/pipelines/index.html

# You can also use services such as databases. Read more on our dev center:
# http://devcenter.wercker.com/docs/services/index.html
# services:
    # - postgres
    # http://devcenter.wercker.com/docs/services/postgresql.html

    # - mongodb
    # http://devcenter.wercker.com/docs/services/mongodb.html
build:
  # The steps that will be executed on build
  # Steps make up the actions in your pipeline
  # Read more about steps on our dev center:
  # http://devcenter.wercker.com/docs/steps/index.html
  steps:
    # A step that executes `npm install` command
    - npm-install
    # A step that executes `npm test` command
    - npm-test

    # A custom script step, name value is used in the UI
    # and the code value contains the command that get executed
    - script:
        name: echo nodejs information
        code: |
          echo "node version $(node -v) running"
          echo "npm version $(npm -v) running"

deploy:
  steps:
    - add-ssh-key:
        keyname: OPENSHIFT_SSH_KEY
        host: $OPENSHIFT_HOST
    - add-to-known_hosts:
        hostname: $OPENSHIFT_HOST
    - script:
        name: git setup
        code: |
          git config --global user.email $EMAIL_ADDRESS
          git config --global user.name $USER_NAME
          git config --global push.default matching
    - script:
        name: deploy
        code: |
          git push $OPENSHIFT_GIT_URL $OPENSHIFT_BRANCH
```

## Step 4

Go to the Wercker settings for your app and create a new ssh key pair named `OPENSHIFT_SSH_KEY` (or whatever the hell you want to call it, but i'll use `OPENSHIFT_SSH_KEY` for the rest of this tutorial ).

![](https://3.bp.blogspot.com/-y4r_TL_aKZ4/V0U-ydhE2EI/AAAAAAAAAks/1NrJRx3q7ZkiHc2vy5QikPdLbhO92JBMQCLcB/s1600/Capture.PNG) 

Copy the public key to Openshift. You could call it `wercker`, but, it's a free world.

![](https://4.bp.blogspot.com/-r7q46SKvBhc/V0VAaj2CO9I/AAAAAAAAAk4/DtimXb4PJoYjDDKaWeNHRjXOWjgCxotRwCLcB/s1600/Capture.PNG) 

## Step 5
Create a new pipeline from the wercker settings for your app called `deploy-to-openshift` ( or whatever you ... blah, blah, blah ) and set the YML pipeline name as `deploy` (unless you changed it in the `wercker.yml` file ).

Since we are chaining this pipeline to the default `build` pipeline, we leave the Hook type to default.

![](https://2.bp.blogspot.com/-WC7CuWyTAxs/V0albbVGajI/AAAAAAAAAlk/2E5dPI4IQNcTrTBuAMxUXX-pM9UmenojACLcB/s1600/Capture.PNG)

## Step 6

Add the Following environment variables to the `deploy-to-openshift` pipeline.

* `OPENSHIFT_SSH_KEY` : It's an ssh key pair and yeah it's the one we created in `Step 4`
* `OPENSHIFT_HOST` : The application url from openshift without `http://`. Copy the url with the `rhcloud.com` domain ( Even if you're using a custom domain ).   
* `OPENSHIFT_GIT_URL` : The git url given to you by Openshift.
* `OPENSHIFT_BRANCH` : The branch to which you want to upload to. it's `master` by default in Openshift.
* `EMAIL_ADDRESS` : Bitbucket email address.
* `USER_NAME` : Bitbucket username.

![](https://1.bp.blogspot.com/-yDABnlwql2E/V0am2zf7kfI/AAAAAAAAAlw/184n-9fJfeIu83pi2sLElEC8UtLK1mTCACLcB/s1600/Capture.PNG)

## Step 7

Chain the `deploy-to-openshift` pipeline to the `build` pipeline on the `master` branch ( or... blah blah blah ) in the workflow settings area for your app.

![](https://4.bp.blogspot.com/-rkeGA-CGu5s/V0ao_NeP5lI/AAAAAAAAAl8/0xusqDpFVNsQgu753Sup8gWbIT28GUrvACLcB/s1600/Capture.PNG)

## Step 8

Push a commit on the `master` to bitbucket and see your pipeline come to life!