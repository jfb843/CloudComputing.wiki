# Current Project Status
1. We created our first linear regression model using **single sort** command on 52 datasets. 36 datasets were used to train our model, and the rest were used to test. 
* The percent error of our model is shown in the figure below between train datasets and test datasets. In general, the model performed well on mid to large datasets and resulted in small percent errors. However, the performance varied for smaller datasets. In particular, we noticed a significant rise in percent error when file sizes dropped below 25 Kb in size.
![](https://github.com/jfb843/CloudComputing/blob/master/checkpt1/lr.png)

2. We created our more complex linear regression model using **multi-commands** on over 100 datasets. 
* From our original 52 datasets, we took in our TA's advice to use the existing datasets to generate > 100 datasets. We randomly duplicated all the files to create files of various sizes and also wrote scripts to properly concatenate various combinations of files together. With these 100 files, we split 70% of them into "train" files and the rest into "test" files. We then generated 100 scripts that has 1-3 commands of either sort, max, or min on random columns. For 70 of the scripts, it would randomly use different combinations of "train" files. For 30 of the scripts, it would randomly use different combinations of "test" files. 

3. We planned on how we will tackle the progressive deadline problem by predicting resources dynamically over time (ie. as different workers are available, x number of scripts are running at time 1, and y number of scripts are running at time2).
* [shar pls explain here]

# Meetings
### March 29th
* Write scripts to organize and download datasets
* Plan how to evaluate model's performance
* Start the architecture for building a linear regression model 
### April 5th
*  Update on preliminary results for the initial model 
*  Plan Midterm Presentation
### April 10th
* Practiced Midterm Presentation
### April 12th
* Finalized what features to develop
* Decided on how to generate 100 datasets from existing datasets
* Organized how to create scripts that will have multi-commands of varying datasets
* Create a plan to tackle progressive deadlines by simulating different cluster configurations, submitting different amounts of work, and finding out the amount of resources that change dynamically at a given time
### April 17th
* Met with the professor to discuss how to build on the feature set and answer questions on progressive deadlines
* Finish compiling datasets and running script to generate 100 scripts to prepare for label space and modeling

# Member's Work
### Amy He


### Heather Han


### Jennifer Baron


### Sharmila Tamby


# Results


# Next Steps
* Incorporate grep and sum commands to our multi-commands model 
* Include amount of resources available in the cluster as features: We will change cluster configuration such as number of workers for the job, and see whether model can predict resources in various configurations and adapt. 
* We are currently assuming that each script has the full resources. We will also want to predict script's CPU resource when other scripts are concurrently running at the same time. This will help towards our progressive deadline goal, because we are testing whether a ML model can dynamically predict resources as varying number of scripts run at at time, instead of making one prediction in the beginning of how long a script will take.
* Create research poster and write final paper 

# Code Repository
We will have our code on this GitHub repository. Commands are written on the README.

[we need to add commands on the README]