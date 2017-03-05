# Extract

## A. Requirements for Extract API
1. installed MySQL, watch the demonstration with the WinXP-MySQL5.6 at video clip https://www.youtube.com/watch?v=4xnlArTldKo 
2. Java JDK1.6 and above, watch the demonstration with WinXP-Java1.6 at video clip https://www.youtube.com/watch?v=wj9hoAUaFs8
3. Extract API (in zip file)

## B. Step-by-step for preparing scripts for data mart, e.g. Iris dataset
* Suppose that the raw data file of data mart is created as follows.
```
5.1,3.5,1.4,0.2,Iris-setosa
4.9,3.0,1.4,0.2,Iris-setosa
7.0,3.2,4.7,1.4,Iris-versicolor
6.4,3.2,4.5,1.5,Iris-versicolor
6.3,3.3,6.0,2.5,Iris-virginica
5.8,2.7,5.1,1.9,Iris-virginica
...
```
* Note that first four and fifth columns are the features and target class.
* Create the following Java class for invoking Extract's API and converting the given columns into Extract database scripts. Note that there are five parts, i.e. A to E, to be modified as the sample Java code as follows.
```
...
import java.util.ArrayList;
import edu.wou.extract.cmdline.DatabaseObject;
public class MyIris
{
	DatabaseObject dbObj = null;
	ArrayList<String> features = new ArrayList<String>();
	ArrayList<String> featureDesc = new ArrayList<String>();
	ArrayList<String> featureType = new ArrayList<String>();
	ArrayList<String> featureDataType = new ArrayList<String>();
	ArrayList<String> ids = new ArrayList<String>();
	// for rule
	ArrayList<String> classID = new ArrayList<String>();
	ArrayList<String> classDescVal = new ArrayList<String>();
	ArrayList<String> classDescName = new ArrayList<String>();
	// for initial data Data Mark
	ArrayList<String> column = new ArrayList<String>();
	ArrayList<String> columnDesc = new ArrayList<String>();
	ArrayList<String> columnType = new ArrayList<String>();
	ArrayList<String> columnDataType = new ArrayList<String>();
	String columnCode = null;
	String vColumnCode = null; 
	
	private void doIris()
	{
		// =========================================
		// Part A: Customize below lines for your dataset
		// =========================================
		String DMID = "IRIS";
		String DMShortName = "datamart5";
		String rawTable = "IRIS";
		String rawTableID = "REC_ID";
		String classColumnName = "CLASS";
		int classColumnPosition = 5;// position at raw data file
		String localPath = "/home/choojun/workspace/extract4/dataset/";
		String INPUT_DATA_FILE = localPath + "iris.data";
		dbObj = new DatabaseObject(INPUT_DATA_FILE);

		// =========================================
		// Part B: Customize below lines for your data set
		// =========================================
		features = new ArrayList<String>();
		
		// 1st feature
		features.add("SEPAL_LE");
		featureDesc.add("Sepal LE");
		featureType.add("F");
		featureDataType.add("N");

		// 2nd feature
		features.add("SEPAL_WD");
		featureDesc.add("Sepal WD");
		featureType.add("F");
		featureDataType.add("N");

		// 3rd feature
		features.add("PETAL_LE");
		featureDesc.add("Petal LE");
		featureType.add("F");
		featureDataType.add("N");

		// 4th feature
		features.add("PETAL_WD");
		featureDesc.add("Petal WD");
		featureType.add("F");
		featureDataType.add("N");

		// =========================================
		// Part C: Customize below lines for your data set
		// =========================================
		ids = new ArrayList<String>();
		ids.add("3"); // for 1st feature 
		ids.add("4"); // for 2nd feature
		ids.add("5"); // for 3rd feature
		ids.add("6"); // for 4th feature

		// =========================================
		// Part D: Customize below lines for your data set
		// =========================================
		classID = new ArrayList<String>();
		classDescVal = new ArrayList<String>();
		classDescName = new ArrayList<String>();
		
		// 1st type of target
		classID.add("0");
		classDescVal.add("Iris-Setosa");
		classDescName.add("Iris-Setosa");
		
		// 2nd type of target
		classID.add("1");
		classDescVal.add("Iris-Versicolor");
		classDescName.add("Iris-Versicolor");
		
		// 3rd type of target
		classID.add("2");
		classDescVal.add("Iris-Virginica");
		classDescName.add("Iris-Virginica");

		// =========================================
		// Part E: below lines are generic in Extract API (do not change them)
		// =========================================

		dbObj.createTables(DMID, rawTable, rawTable + "DATA", features,
				classColumnName, rawTableID);
		dbObj.createViews(DMID, ids, features, classColumnName);

		vColumnCode = "dmvcol"+DMID.toLowerCase();
		columnCode = "dmcol"+DMID.toLowerCase();
		// position at ArrayList
		column = (ArrayList<String>) features.clone();
		column.add(0, rawTableID);
		column.add(1, classColumnName);
		// position at ArrayList
		columnDesc = (ArrayList<String>) featureDesc.clone();
		columnDesc.add(0, "Record ID");
		columnDesc.add(1, "Class Type");
		// position at ArrayList
		columnType = (ArrayList<String>) featureType.clone();
		columnType.add(0, "R"); // R=Reference ID for Data mart
		columnType.add(1, "C"); // C=Class
		// position at ArrayList
		columnDataType = (ArrayList<String>) featureDataType.clone();
		columnDataType.add(0, "N"); // N=Numeric
		columnDataType.add(1, "N"); // N=Numeric

		dbObj.initData(DMID, DMShortName, rawTable, rawTable + "DATA", rawTableID,
				classID, classDescVal, classDescName, features, classColumnName,
				classColumnPosition, INPUT_DATA_FILE, ",", column, columnDesc,
				columnType, columnDataType, columnCode, vColumnCode);
		dbObj = null;
	}

	public static void main(String[] args)
	{
		MyIris myObj = new MyIris();
		myObj.doIris();
	}
}
```
* Note that the generated output files will be located at as given path in variable _localPath_, i.e. /home/choojun/workspace/extract4/dataset/
* Please proceed with the 3rd step as stated at below section.

## C. Step-by-step for using Extract 4.x via command line
1. create MySQL database instance, i.e. ig, using pre-defined login id and password (id: root, password: password)
2. create MySQL database objects for Extract 4.x , which is prepared in file dbscript/extract4_mysql.sql, into database instance ig.
3. create MYSQL database objects for IRIS data mart, which is prepared in file dataset/iris.data_*.sql, into database instance ig. The sequence of executing the data mart scripts is i) iris.data_tables.sql, ii) iris.data_views.sql, and iii) iris.data_initdata.sql
4. configure Extract 4.x via file conf/extract.properties. Note that the path of log4j is required in this configuration.
5. perform command line execution for the FMM/FAM network training, rule extraction, and prediction. Note that these steps are demonstrated (extract 4.0 release 20160320) in video clip https://www.youtube.com/watch?v=9b99nmila88

##  D. Step-by-step for using Extract 4.x via API invocation
* Suppose that you have declared the following objects in a Java class
```
...
// 100 for FAM
// 400 for FMM
int network = 400;
String propFilePath = "/home/choojun/workspace/extract4/conf/extract.properties";
String dataFilePath = "/home/choojun/workspace/extract4/sample/iris_data_predictdata.txt";
...
```

### D1. Invoking Extract API for the network training
* Add the following lines into your Java class
```
...
import edu.wou.extract.ExtractOutput;
import edu.wou.extract.cmdline.Training;
...
Training myObj = new Training();
ExtractOutput eo = myObj.runIt(network, propFilePath);
myObj = null;
System.out.println("Voted Accuracy=" + eo.getVotedAccuracy());
System.out.println("Sensitivity=" + eo.getVotedSensitivity());
System.out.println("Specificity=" + eo.getVotedSpecificity());
System.out.println("Best Theta=" + eo.getBestRhoTheta());
System.out.println("Best Gamma=" + eo.getBestBetaGamma());
```
* Only sample records with TRFLAG='A' will be trainned. No training will be in place for samples records with TRFLAG='T'. TRFLAG is kept in the database table object OBDDATA, for example of datamart OBD.
* Watch the step-step guide for weight reloading at video clip https://www.youtube.com/watch?v=D8YtE18v-6I

### D2. Invoking Extract API for the network rule extraction
* Add the following lines into your Java class
```
...
import edu.wou.extract.ExtractAnalysis;
import edu.wou.extract.cmdline.RuleExtraction;
...
RuleExtraction myObj = new RuleExtraction();
ExtractAnalysis[] ea = myObj.runIt(network, propFilePath);
myObj = null;
for (int i = 0; i < ea.length; i++)
{
   System.out.println("rule=" + ea[i].getRuleId());
   System.out.println("feature=" + ea[i].getFeature());
   System.out.println("lower bound=" + ea[i].getlBound());
   System.out.println("upper bound=" + ea[i].getuBound());
   System.out.println("confidence level=" + ea[i].getCfValue());
   System.out.println("target class=" + ea[i].getTargetClass());
}
```

### D3. Invoking Extract API for the network predicting
* Add the following lines into your Java class
```
...
import edu.wou.extract.ExtractOutput;
import edu.wou.extract.cmdline.Prediction;
...
Predicting myObj = new Predicting();
ExtractOutput eo = myObj.runIt(network, propFilePath, dataFilePath);
myObj = null;
System.out.println("Target class=" + eo.getAllTargetClass());
System.out.println("Confidence level=" + eo.getAllTargetClassCL());
```

### D4. Outputs
* extract 4.0 release 20160320: Retrieve outputs from the log file
* extract 4.0 release 20160323 and later: Retrieve outputs from the log file and APIs


## E. Supported configurable functionalities in extract.properties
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
# reload_weights: true = enable network to retrieve back old prototype, false = network will learn the available samples (TRFALG='A') to form new prototype. Note that no training will be performed if all samples with TRFLAG='T'
reload_weights=false
# ruleOn: true = enable rule extraction; false = disable rule extraction
ruleOn=true
# autoTune: true = enable network to auto tune suitable network parameter, false = user need to manual insert network parameter of arta_beta and arta_rho
autoTune=true
# missing data: true = enable estimation missing features, false = disable estimation missing features
missing_data=true
# for fmm: true = classification (must apply this in version 4.x); false = clustering (not supported in version 4.x)
classify=true

# job is data mart set name with convention: <name>;<name>DATA;VIEW<name>NORMDATA;VIEW<name>NORMTRAINDATA;VIEW<name>NORMPREDICTDATA;1=rec_id,2=class,3=<feature1>,...
job=IRIS;IRISDATA;VIEWIRISNORMDATA;VIEWIRISNORMTRAINDATA;VIEWIRISNORMPREDICTDATA;1=rec_id,2=class,3=Sepal_le,4=Sepal_wd,5=Petal_le,6=Petal_wd
```

## F. Sample output of FMM Training
```
2016-03-18 09:46:36,551: WOU Extract 4.0.0.201703 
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

## G. Sample output of FMM Rule Extraction
```
2016-03-18 09:47:10,702: WOU Extract 4.0.0.201703 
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

## H. Sample output of FMM Prediction
```
2016-03-18 09:47:49,306: Taken input:1: 3=5.3 4=3.7 5=1.5 6=0.2  
2016-03-18 09:47:49,307: Taken input:2: 3=5.3 4=3.7 5=1.5 6=0.3  
2016-03-18 09:47:49,307: Taken input:3: 3=5.3 4=3.7 5=1.5 6=0.4  
2016-03-18 09:47:49,313: WOU Extract 4.0.0.201703 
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