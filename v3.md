# Version 3 for Extract

## Requirements for Extract API
1. installed MySQL, watch the demonstration with the WinXP-MySQL5.6 at YouTube https://www.youtube.com/watch?v=4xnlArTldKo 
2. Java JDK1.6 and above
3. Extract API (in zip file)

## Step-by-step for loading created data mart, e.g. IRIS data set, into MySQL

## Step-by-step for performing command line execution for FAM/FMM Training

## Step-by-step for performing command line execution for FAM/FMM Rule Extraction

## Step-by-step for performing command line execution for FAM/FMM Prediction

## Step-by-step for preparing scripts for data mart, e.g. PID

## Supported configurable functionalities in extract.properties
```
#####################
# Database parameters
#####################
db_authentication=server
db_user_id=xxxx
db_password=xxxx
db_url=jdbc:mysql://localhost/ig?autoReconnect=true&useUnicode=true&characterEncoding=utf8
db_driver=com.mysql.jdbc.Driver

# db_schema=system
db_schema=

####################
# Logging parameters
####################
log4j_lcf=/home/choojun/workspace_wou/extract2/src/log4j.xml

##################################
#Parameters in USM Extract
##################################
# learning parameter for FAM & PFAM: 
# 0 < arta_beta <= 1 where value arta_beta -> 0, network is more resistance to noisy data;  
# value arta_beta -> 1, network is less resistance to noisy data. default = 1.0
arta_beta=1.0
# vigilance parameter for FAM & PFAM: 
# 0 <= arta_rho/TestARTa_rho <= 1 to test the similarity of the given test samples with the prototype coded by network. 
# arta_rho/TestARTa_rho -> 0, system will pass the test simples with less similarity; arta_rho/TestARTa_rho -> 1, system requires more similarity to pass the test samples with the selected prototype. default = 0.0
arta_rho=0.5
TestARTa_rho=0.0

# expansion parameter for FMM:
# 0 < theta <= 1 where value theta -> 0, network will create more hyperboxes; theta -> 1, network will create include more input samples into a hyperbox.
theta=0.4
# sensitivity parameter for FMM
gamma=4.0

# fuzzification parameter for FCM incomplete data
fuzziNum=2
# FCM-based strategies for incomplete data: 1=WDS; 2=OCS; 3=NPS
fcmType=3

# seed: value control random number, fixed seed or random seed (if seed == 0)
seed=0
# iNominator/iDenominator: total number of raw data to be train set and remaining as test set. default = 2/3
iNominator=2
iDenominator=3
# Number of Voter: number of network in FAM/FMM, noVoter need to be greater or equal to one (1)
noVoter=1

# pruning threshold: threshold (0 <= x < 1) to prune those less confidence prototype. value x -> 0, system will prune less prototype; value x -> 1, system will keep only those very high condifence prototype, default = 0.4
uthreshold=0.5
# Randomization on distributing training and testing data
random1=true
# Randomization on training data
random2=true
# reload_weights: true = enable network to retrieve back old prototype, false = network will re-learn all the available samples to form new prototype
reload_weights=false
# ruleOn: true = enable rule extraction; false = disable rule extraction
ruleOn=true
# autoTune: true = enable network to auto tune suitable network parameter, false = user need to manual insert network parameter of arta_beta and arta_rho
autoTune=true
# missing data: true = enable estimation missing features, false = disable estimation missing features
missing_data=true
# for fmm: true = classification (must apply this in version 3.x); false = clustering (not supported in version 3.x)
classify=true

# job is data mart set name with convention: <name>;<name>DATA;VIEW<name>NORMDATA;VIEW<name>NORMTRAINDATA;VIEW<name>NORMPREDICTDATA;1=rec_id,2=class,3=<feature1>,...
job=IRIS;IRISDATA;VIEWIRISNORMDATA;VIEWIRISNORMTRAINDATA;VIEWIRISNORMPREDICTDATA;1=rec_id,2=class,3=Sepal_le,4=Sepal_wd,5=Petal_le,6=Petal_wd
```