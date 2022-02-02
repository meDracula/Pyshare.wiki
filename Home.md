Welcome to the Pyshare wiki!

Here we are developing in a 3 long-lived branch structure.
1. deployment
2. base
3. styling

## Deployment 
_deployment_ represent conversion of code into deploying packaging onto main.
Deployment focus on maintaining and deliver working code onto the _main_ branch.


## Base
_base_ is the development branch where code is develop to run and give a feature rich Pyshare project.
When a feature is getting to be develop, you then create a new branch from the _base_ branch.
```sh
$ git checkout base
$ git checkout -b base-<feature-name>
```
When the feature is completed push up the feature branch and on github create a merge request and select the branch _base_ as
to merge into. If need select a review if other issues are being develop that may interfere.
```sh
$ git add .
$ git commit 
$ git push origin base-<feature-name>
```
The base branch will over time merge into deployment.

## Styling
_styling_ is the branch for styling the website and is the pure of frontend. 
This branch will be merged from _main_ and will focus development on styling and when finished the
commits will be push into the _base_ branch.
```sh
$ git commit 
$ git push origin styling-<feature-name>
```
And on github create a pull request onto the **_base_ branch**


The Pyshare MongoDB Database, Checkout pages -> 
> **NOTE** This project will continue until February 16
