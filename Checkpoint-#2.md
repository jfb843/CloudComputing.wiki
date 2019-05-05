# Evaluation Plan
We will evaluate model performance based off of the error plots. Previous studies of this kind (https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=5598218) Next, they evaluate the usefulness of the predictions using mean absolute error, and confidence intervals to show the error distribution.
We plan to evaluate the performance of our models using a training and test set. We will measure the percent error for each script. The metric evaluates how well the predicted CPU resource compared to the true CPU resource.

# Current Project Status and Results
### 1. We created our first linear regression model using **single sort** command on 52 datasets. 36 datasets were used to train our model, and the rest was used to test. 

* The percent error of our model is shown in the figure below between train datasets and test datasets. In general, the model performed well on mid to large datasets and resulted in small percent errors. However, the performance varied for smaller datasets. In particular, we noticed a significant rise in percent error when file sizes dropped below 25 Kb in size.
<p align="center">
  <img src="https://github.com/jfb843/CloudComputing/blob/master/checkpt1/lr.png" width="600">
</p>

### 2. We concatenated datasets to generate larger datasets
* From our original 52 datasets, we took in our TA's advice to use the existing datasets to generate > 100 datasets. We randomly duplicated all the files to create files of various sizes and also wrote scripts to properly concatenate various combinations of files together. With these 100 files, we split 70% of them into "train" files and the rest into "test" files. 

* Below is a histogram of the file sizes and graphs that depict file size vs. sort/max/min time plots. 
* Correlations for each graph is as follows:
    * File size and sort time: .93
    * File size and max time: .98
    * File size and min time: .98


<p align="center">
  <img src="https://github.com/jfb843/CloudComputing/blob/master/data_exploration/FileSizeHistogram.png" width="500">
  <img src="https://github.com/jfb843/CloudComputing/blob/master/data_exploration/SortTime.png" width="500">
  <img src="https://github.com/jfb843/CloudComputing/blob/master/data_exploration/MaxTime.png" width="500">
  <img src="https://github.com/jfb843/CloudComputing/blob/master/data_exploration/MinTime.png" width="500">
</p>

### 3. We created our more complex linear regression model using **multi-commands** on over 100 datasets. 

* We generated 100 scripts that have 1-3 commands of either sort, max, or min on random columns. For 70 of the scripts, it would randomly use different combinations of "train" files. For 30 of the scripts, it would randomly use different combinations of "test" files. 

* We decided that our features for each script will be the number of a certain command, size of the input file a certain command will be running, and the number of lines a certain command will be running. script_info.csv records these features. So, sort_num is the number of sort commands, sort_size is the total size of files that are being sorted, and sort_rows are the number of lines that are being sorted. 

* We then run each of the 100 scripts and recorded the CPU resource each of them needed. With these real CPU labels, we are able to build a model and see how our predicted CPU labels compare (as seen in the graphs below). 

<p align="center">
  <img src="https://github.com/jfb843/CloudComputing/blob/master/model/LR.png" width="600">
  <img src="https://github.com/jfb843/CloudComputing/blob/master/model/RF.png" width="600">
</p>

* We continued to notice a bigger percent error for the smallest files. However, by adding more features in this checkpoint, we do see a significant decrease in the error size compared to a single feature of file size from the first checkpoint. Even when we added multi-commands, the features for each command were able to capture enough information to make good predictions. We also see a better performance in Random Forest compared to Linear Regression. 

* The absolute error in seconds are graphed below. Most of them are below 100 seconds, even with scripts that take hundreds, sometimes thousands of seconds to finish running. However, we plan to increase the runtime of these scripts by adding more commands on each script. 
<p align="center">
  <img src="https://github.com/jfb843/CloudComputing/blob/master/model/LR_hist.png" width="600">
  <img src="https://github.com/jfb843/CloudComputing/blob/master/model/RF_hist.png" width="600">
</p>

### 3. We planned on how we will tackle the progressive deadline problem by predicting resources dynamically over time (ie. as different workers are available, x number of scripts are running at time 1, and y number of scripts are running at time 2).
* Paper on progressive deadlines: http://www.cs.cmu.edu/~ksgardne/Infocom15.pdf
* Progressive deadlines is a proposed solution to the problem of server-side scheduling for jobs that have different pieces. The paper describes an example: in the case of video streaming, consider two clients. Suppose one client requests content from a server with limited resources. Normally, if the content is not delivered by the deadline, the content is lost. However, the idea of progressive deadlines is to develop progressive, or partial deadlines in which each piece of work has its own deadline. Thus, one job can have multiple deadlines. This way, even if one piece of a job is not completed by its deadline and is lost, the subsequent pieces of the job still have the potential to be delivered on time. This minimizes content loss.
* We plan to implement progressive deadlines by modularizing the commands used in each script. Paralleling the idea of video streaming, we propose setting a different deadline for each command used in the scripts. This way, even if one command misses a deadline, the subsequent commands in the script can still be performed.
* We will compare the performance of predicting **one** time before submitting script versus predicting **many** times on one script, by making one prediction per modular task of that script. 

# Member's Work
### Amy He
* Wrote script generate_scripts.py to generate 100 scripts with random commands and input files (the 100 scripts stored in folder /scripts)
* Create scripts_info.csv to record the features and commands of each of the 100 scripts
* Debugged linear regression model and wrote calculations for performance metrics in models.py
* Organized plan on how to build feature space from single sort command to multi-commands and cluster configuration
* Write up script instructions for README
* Wrote Wiki's Current Project Status, Meetings, and Next Steps
* Reorganize GitHub to separate results from Checkpoint 1

### Heather Han
* Generated percent error plots for the preliminary model with single sort commands on each file 
* Wrote script ```run.sh``` for easy workflow pipeline
* Updated ```README``` with instructions to run the code
* Ran 100 scripts and labeled the CPU time resource for each script (in ```models```)
* Built linear regression and random forest models in ```models.py```
* Evaluated linear regression and random forest models by creating percent error and absolute error plots (in ```models```)
* Reorganized GitHub by moving all model-related files into ```model```, organizing the script files, and removing old irrelevant files
* Contributed to Wiki's Current Project Status section

### Jennifer Baron
* Wrote bash and python scripts to generate random datasets
* Generated plots to visualize range of file sizes and its correlation with CPU on sort, max, min commands
* Contributed to script ```get_data.sh``` for easy workflow pipeline
* Added data exploration histogram plots to Wiki's current Project Status section

### Sharmila Tamby
* Wrote bash and python scripts to generate random datasets
* Wrote script ./requirements.sh for easy setup
* Generated information (file size, number of rows, number of columns) of >100 datasets in size_rows_cols.log
* Generated additional file features on time for sort, max, min commands
* Reorganized GitHub files to have descriptive names and summary of script
* Write up script instructions for README
* Wrote Wiki's Current Project Status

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

# Next Steps
* Incorporate grep commands to our multi-commands model 
* Increase the number of commands in each script from 1-3 to 5-7 to test performance on scripts with longer runtimes
* We are currently assuming that each script has the full resources. We will also want to predict script's CPU resource when other scripts are concurrently running at the same time. This will help towards our progressive deadline goal, because we are testing whether a ML model can dynamically predict resources as varying number of scripts run at at time, instead of making one prediction in the beginning of how long a script will take. As mentioned previously, we will then compare the performance of predicting **one** time before submitting script versus predicting **many** times on one script, by making one prediction per modular task of that script. 
* **[Stretch Goal-Optional]** Include amount of resources available in the cluster as features: We will change cluster configuration such as number of workers for the job, and see whether model can predict resources in various configurations and adapt. 
* Create research poster and write final paper 

# Code Repository
We will have our code on this GitHub repository. Commands are written on the README.