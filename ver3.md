# Version 3 for Extract

## Requirements for Extract API
1. installed MySQL, watch the demonstration with the WinXP-MySQL5.6 at video clip https://www.youtube.com/watch?v=4xnlArTldKo 
2. Java JDK1.6 and above, watch the demonstration with WinXP-Java1.6 at video clip https://www.youtube.com/watch?v=wj9hoAUaFs8
3. Extract API (in zip file)

## Step-by-step for using Extract 3.x via command line
1. create MySQL database instance, i.e. ig, using pre-defined login id and password (id: root, password: password)
2. create MySQL database objects for Extract 3.x , which is prepared in file dbscript/extract3_mysql.sql, into database instance ig.
3. create MYSQL database objects for IRIS data mart, which is prepared in file dataset/iris.data_*.sql, into database instance ig.
4. configure Extract 3.x via file conf/extract.properties. Note that the path of log4j is required in this configuration.
5. perform command line execution for the FMM/FAM network training, rule extraction, and prediction. 

Above demonstrations are captured in video clip. Watch each of them at the following URL.
* extract 3.0 release 20160320: https://www.youtube.com/watch?v=9b99nmila88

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
#Parameters in Extract
##################################
# learning parameter for FAM: 
# 0 < arta_beta <= 1 where value arta_beta -> 0, network is more resistance to noisy data;  
# value arta_beta -> 1, network is less resistance to noisy data. default = 1.0
arta_beta=1.0
# vigilance parameter for FAM: 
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

## Sample output of FMM Training
```
2016-03-18 09:46:36,551: WOU Extract 3.0.0.201603 
2016-03-18 09:46:36,779: theta:0.01: V: Current highest acc sensi speci = 96.07843 100.0 94.117645 
2016-03-18 09:46:37,080: theta:0.17: V: Current highest acc sensi speci = 98.039215 100.0 97.05882 
2016-03-18 09:46:38,244: theta/gamma:0.17/1.0: L: Current highest acc sensi speci = 98.039215 100.0 97.05882 
2016-03-18 09:46:40,250: IRIS: Voted Accuracy=98.039215% 
2016-03-18 09:46:40,250: IRIS: Sensitivity=100.0% 
2016-03-18 09:46:40,251: IRIS: Specificity=97.05882% 
2016-03-18 09:46:40,251: IRIS: Best Theta=0.17 
2016-03-18 09:46:40,251: IRIS: Best Gamma=1.0 
2016-03-18 09:46:40,251: IRIS: FMM Training process done=true, Error free = true 
```

## Sample output of FMM Rule Extraction
```
2016-03-18 09:47:10,702: WOU Extract 3.0.0.201603 
2016-03-18 09:47:10,881: rule 1 feature SEPAL_LE (7.6 to 7.7)  cf 0.8, target Iris-Virginica 
2016-03-18 09:47:10,881: rule 1 feature SEPAL_WD (2.6 to 3.8)  cf 0.8, target Iris-Virginica 
2016-03-18 09:47:10,881: rule 1 feature PETAL_LE (6.6 to 6.9)  cf 0.8, target Iris-Virginica 
2016-03-18 09:47:10,881: rule 1 feature PETAL_WD (2.1 to 2.3)  cf 0.8, target Iris-Virginica 
2016-03-18 09:47:10,881: rule 2 feature SEPAL_LE (5.8 to 6.7)  cf 0.8363637, target Iris-Virginica 
2016-03-18 09:47:10,882: rule 2 feature SEPAL_WD (2.5 to 3.1)  cf 0.8363637, target Iris-Virginica 
2016-03-18 09:47:10,882: rule 2 feature PETAL_LE (5.1 to 5.8)  cf 0.8363637, target Iris-Virginica 
2016-03-18 09:47:10,882: rule 2 feature PETAL_WD (1.8 to 1.9)  cf 0.8363637, target Iris-Virginica 
2016-03-18 09:47:10,882: rule 3 feature SEPAL_LE (5.4 to 6.3)  cf 1.0, target Iris-Versicolor 
2016-03-18 09:47:10,882: rule 3 feature SEPAL_WD (2.8 to 3.3)  cf 1.0, target Iris-Versicolor 
2016-03-18 09:47:10,883: rule 3 feature PETAL_LE (4.5 to 4.7)  cf 1.0, target Iris-Versicolor 
2016-03-18 09:47:10,883: rule 3 feature PETAL_WD (1.2 to 1.6)  cf 1.0, target Iris-Versicolor 
2016-03-18 09:47:10,883: rule 4 feature SEPAL_LE (4.6 to 5.4)  cf 1.0, target Iris-Setosa 
2016-03-18 09:47:10,883: rule 4 feature SEPAL_WD (3.0 to 3.5)  cf 1.0, target Iris-Setosa 
2016-03-18 09:47:10,884: rule 4 feature PETAL_LE (1.2 to 1.9)  cf 1.0, target Iris-Setosa 
2016-03-18 09:47:10,884: rule 4 feature PETAL_WD (0.1 to 0.4)  cf 1.0, target Iris-Setosa 
2016-03-18 09:47:10,884: rule 5 feature SEPAL_LE (6.4 to 6.7)  cf 0.73333335, target Iris-Virginica 
2016-03-18 09:47:10,884: rule 5 feature SEPAL_WD (3.0 to 3.2)  cf 0.73333335, target Iris-Virginica 
2016-03-18 09:47:10,884: rule 5 feature PETAL_LE (5.2 to 5.3)  cf 0.73333335, target Iris-Virginica 
2016-03-18 09:47:10,885: rule 5 feature PETAL_WD (2.3 to 2.3)  cf 0.73333335, target Iris-Virginica 
2016-03-18 09:47:10,885: rule 6 feature SEPAL_LE (6.7 to 7.0)  cf 0.8, target Iris-Setosa 
2016-03-18 09:47:10,885: rule 6 feature SEPAL_WD (3.1 to 3.2)  cf 0.8, target Iris-Setosa 
2016-03-18 09:47:10,885: rule 6 feature PETAL_LE (4.4 to 4.7)  cf 0.8, target Iris-Setosa 
2016-03-18 09:47:10,885: rule 6 feature PETAL_WD (1.4 to 1.5)  cf 0.8, target Iris-Setosa 
2016-03-18 09:47:10,886: rule 7 feature SEPAL_LE (5.1 to 5.1)  cf 0.62857145, target Iris-Versicolor 
2016-03-18 09:47:10,886: rule 7 feature SEPAL_WD (3.8 to 3.8)  cf 0.62857145, target Iris-Versicolor 
2016-03-18 09:47:10,886: rule 7 feature PETAL_LE (1.5 to 1.5)  cf 0.62857145, target Iris-Versicolor 
2016-03-18 09:47:10,886: rule 7 feature PETAL_WD (0.3 to 0.3)  cf 0.62857145, target Iris-Versicolor 
2016-03-18 09:47:10,887: rule 8 feature SEPAL_LE (5.3 to 5.5)  cf 0.6571429, target Iris-Virginica 
2016-03-18 09:47:10,887: rule 8 feature SEPAL_WD (3.7 to 4.2)  cf 0.6571429, target Iris-Virginica 
2016-03-18 09:47:10,887: rule 8 feature PETAL_LE (1.4 to 1.5)  cf 0.6571429, target Iris-Virginica 
2016-03-18 09:47:10,887: rule 8 feature PETAL_WD (0.2 to 0.2)  cf 0.6571429, target Iris-Virginica 
2016-03-18 09:47:10,887: rule 9 feature SEPAL_LE (5.5 to 5.8)  cf 0.8666667, target Iris-Setosa 
2016-03-18 09:47:10,888: rule 9 feature SEPAL_WD (2.3 to 2.7)  cf 0.8666667, target Iris-Setosa 
2016-03-18 09:47:10,888: rule 9 feature PETAL_LE (3.9 to 4.1)  cf 0.8666667, target Iris-Setosa 
2016-03-18 09:47:10,888: rule 9 feature PETAL_WD (1.0 to 1.3)  cf 0.8666667, target Iris-Setosa 
2016-03-18 09:47:10,888: rule 10 feature SEPAL_LE (5.0 to 5.0)  cf 0.6666667, target Iris-Versicolor 
2016-03-18 09:47:10,889: rule 10 feature SEPAL_WD (2.0 to 2.0)  cf 0.6666667, target Iris-Versicolor 
2016-03-18 09:47:10,889: rule 10 feature PETAL_LE (3.5 to 3.5)  cf 0.6666667, target Iris-Versicolor 
2016-03-18 09:47:10,889: rule 10 feature PETAL_WD (1.0 to 1.0)  cf 0.6666667, target Iris-Versicolor 
2016-03-18 09:47:10,908: IRIS: FMM Rule Extraction process done 
```

## Sample output of FMM Prediction
```
2016-03-18 09:47:49,306: Taken input:1: 3=5.3 4=3.7 5=1.5 6=0.2  
2016-03-18 09:47:49,307: Taken input:2: 3=5.3 4=3.7 5=1.5 6=0.3  
2016-03-18 09:47:49,307: Taken input:3: 3=5.3 4=3.7 5=1.5 6=0.4  
2016-03-18 09:47:49,313: WOU Extract 3.0.0.201603 
2016-03-18 09:47:50,206: IRIS: Normalized input data:3=0.27777782 6=0.041666668 5=0.084745765 4=0.7083334  
2016-03-18 09:47:50,206: IRIS: Target class:0.0(1.0) 
2016-03-18 09:47:50,207: IRIS: FMM Prediction process done=true, Error free = true 
2016-03-18 09:47:50,207: IRIS: ----------------------------------------------- 
2016-03-18 09:47:50,239: IRIS: Normalized input data:3=0.27777782 6=0.083333336 5=0.084745765 4=0.7083334  
2016-03-18 09:47:50,239: IRIS: Target class:0.0(1.0) 
2016-03-18 09:47:50,239: IRIS: FMM Prediction process done=true, Error free = true 
2016-03-18 09:47:50,240: IRIS: ----------------------------------------------- 
2016-03-18 09:47:50,271: IRIS: Normalized input data:3=0.27777782 6=0.125 5=0.084745765 4=0.7083334  
2016-03-18 09:47:50,271: IRIS: Target class:0.0(1.0) 
2016-03-18 09:47:50,271: IRIS: FMM Prediction process done=true, Error free = true 
2016-03-18 09:47:50,271: IRIS: ----------------------------------------------- 
```