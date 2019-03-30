# Current Project Status
We spent the first checkpoint familiarizing with Apache Hadoop and explored options to run it locally or externally. Because Dataproc allows us to run Hadoop easily on Google Cloud Platform, we decided with this option and have now set up the necessary clusters to run scripts. Additionally, we have done more literature review in order to find which "resources" are most important to predict for popular scheduling heuristics. Next, we explored and accumulated data sets of varying sizes to prepare as inputs into our machine learning model. 
The datasets and the functions we plan to apply to different columns can be found here: https://docs.google.com/spreadsheets/d/1WhPQ2AdIrok9ErhteFTvij7eMW7_6Q7YXet6LHuInYE/edit?usp=sharing
Finally, we explored how file length relates to the length of the job. Results are discussed in the Preliminary Results section below.

# Member's Work
### Amy He
* Learned to install Hadoop locally 
* Familiarized Hadoop's functions: https://blog.matthewrathbone.com/2013/04/17/what-is-hadoop.html
* Set up Google Dataproc in order to run Apache Hadoop on Google Cloud Platform: https://medium.com/google-cloud/launch-a-hadoop-cluster-in-90-seconds-or-less-in-google-cloud-dataproc-b3acc1c02598 
* Filled out Wiki's project status and next steps 
* Downloaded Kaggle CLI: https://github.com/Kaggle/kaggle-api
* Ran plots for preliminary results below to show what range of data we have so far

### Heather Han
* Learned to install Hadoop locally 
* Found medium and large datasets on Kaggle
* Downloaded Kaggle API: https://github.com/Kaggle/kaggle-api
* Wrote bash script to download all datasets
* Set up Google Dataproc in order to run Apache Hadoop on Google Cloud Platform: https://medium.com/google-cloud/launch-a-hadoop-cluster-in-90-seconds-or-less-in-google-cloud-dataproc-b3acc1c02598 

### Jennifer Baron
* Learned to install Hadoop locally 
* Researched which resources would be the most helpful scheduling heuristic for our model. We decided to focus on predicting expected time for our scheduling model. The paper by Izakian, Hesam, et al, mentions many different types of heuristics which all use time as a measure to predict various tasks. We originally thought about also focusing on predicting memory. However, after reading the paper by Reig, Gemma, et al. we deciding against predicting memory. The paper mentions that, "predicting memory is less accurate" when it comes to scheduling algorithms.
  * Izakian, Hesam, et al. “Comparison of Heuristics for Scheduling Independent Tasks on Heterogeneous Distributed Environments.” 2009 International Joint Conference on Computational Sciences and Optimization, 2009, doi:10.1109/cso.2009.487
       * https://ieeexplore.ieee.org/document/5193632 
  * Reig, Gemma, et al. “Prediction of Job Resource Requirements for Deadline Schedulers to Manage High-Level SLAs on the Cloud.” 2010 Ninth IEEE International Symposium on Network Computing and Applications, 2010, doi:10.1109/nca.2010.28.
       *  https://ieeexplore.ieee.org/document/5598218fbclid=IwAR2EzUmJVZoTxkRGG89k9MHREyz9SvMd9IphIkFuh0Ar9IkwXVBJHYuU4bs
* Downloaded Kaggle API: https://github.com/Kaggle/kaggle-api
* Set up Google Dataproc in order to run Apache Hadoop on Google Cloud Platform: https://medium.com/google-cloud/launch-a-hadoop-cluster-in-90-seconds-or-less-in-google-cloud-dataproc-b3acc1c02598 

### Sharmila Tamby
* Learned to install Hadoop locally 
* Familiarized Hadoop's functions: https://blog.matthewrathbone.com/2013/04/17/what-is-hadoop.html
* Found and downloaded datasets of varying sizes to use in our model (small datasets < 10 MB, medium 10 MB-1 GB, large > 1GB)
* Parsed through each data set to determine which functions (grep, sort, max, min, etc.) will be used on which columns 
* Set up Google Dataproc in order to run Apache Hadoop on Google Cloud Platform: https://medium.com/google-cloud/launch-a-hadoop-cluster-in-90-seconds-or-less-in-google-cloud-dataproc-b3acc1c02598 
* Downloaded Kaggle CLI: https://github.com/Kaggle/kaggle-api

# Preliminary Results
Below is a graph of the ranges in time it takes to sort the files by a specific column:

![](https://github.com/jfb843/CloudComputing/blob/master/Time_Range_Sort.JPG)

And here is a graph showing how the file size may relate to the time above. They have a 0.91 correlation, which shows as a proof of concept, that ML can derive predictive features to predict time as a resource for scheduling. 

![](https://github.com/jfb843/CloudComputing/blob/master/Time_Mem_Cor.JPG)

# Next Steps  
* Prepare for midterm presentation
* Literature review to have a list of preliminary features to predict time and memory to complete jobs
* Create a variety of scripts with different combinations of commands (grep, sort, sum, max, min)
* Implement the basic architecture for GLM, Ridge Regression, and Decision Tree models 
* Add larger datasets (potentially genomic datasets) to test on

# Code Repository
We will have our code on this GitHub repository.
* datasets.sh is a script to download all the datasets we plan to test and train on. To run: ./datasets.sh

