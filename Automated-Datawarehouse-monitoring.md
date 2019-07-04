
Automated Data warehouse Scheduling and Monitoring

Sebastin Stephen

Datawarehouse Engineer, Gjensidige Bank, Oslo, Norway
 
E-mail: seb4uchinky@gmail.com
Abstract
One of main challenges in Huge Datawarehouse maintenance is Monitoring of ETL jobs, Making sure data is loaded as expected within SLA agreed time and  Maintaining good Data Quality . Usually, this requires a team of people ranging from 5 to 10 Engineers and can be extended depending on the volume, complexity and Geographical variations. What if, if its possible to do all this with just 1 or 2 without compromising on the quality. This Publication would provide clear description on how to automate the Datawarehouse scheduling, monitoring and maintenance setup intelligently and also provide holistic Data visualization on what’s happening and also why it happened in case of incidents. Here, the methodology is described with selective choice of tools used, yet it can be easily generalized for any Data warehousing tools.

Keywords: data warehousing, Automation, Data Visualization, Intelligent Monitoring.

 


1. What is a Datawarehouse

A data warehouse (DW) is a Consolidated collection of information and data derived from various data generating sources of any organisation. An IT data warehouse is designed to store data, Intrepret it and create insights which could support business decisions by allowing data consolidation, analysis and reporting at different aggregate levels.
Data is populated into the DW through the processes of extraction, transformation and loading from various source systems.

2. Prime Problems in Datawarehouse Maintenance
In any Datawarehouse operational phase, Many organisations struggle to ripe the benefit of buidling huge datawarehouse as the reports will not be ready in time , if so data will still be of bad quality.
This causes increase in maintanence cost, loosing trust on data insights to management team .
 
 
2.1. Data Availability :
Most of organisations has SLA (Serivce Line Agreements) on the Data warehouses which gets breeched due to the error in ETL loading and data not available on time . In an Finance Organisation I worked , Datawarehouse had to complete its night jobs loading more than 4000 Data pipeline from 14 different source systems, 6 different data formats . Total Volume of loaded daily would exceed 4 Billion records . We had dependent jobs in this structure . Hence if any one datapipeline fails , all its dependent jobs may have impact . This example seem Humongous but this is the sad reality of expectation of datawarehouse of many mid to big enterprises.
 
 
 
2.2. Data Quality :
In general , Datawarehouse Star architecture will have Dimensions(Subject area Entities) and Fact(Tables with actual measures and KPI’s) . Both of these require very high data quality in order to make accurate reporting . Especially in Banking, Finance and Trading organisations , a simple wrong update of an numeric sign, currency value can cause huge impact in reporting. Data quality standards varies according to the data usage both of dimension and Fact tables. As in previous example of more than 4000 Jobs every night, maintaining and checking data quality of loaded tables and files is next to impossible and labour intensive.
 
2.3. Infrastructure Issue :
Even though today there are much Hype on Cloud datawarehouse, Still 95% of Enterprise Datawarehouse are on premise Datawarehouses with varied size and numbers of servers involved . Some Enterprise with presence of different geography has to load data in their single datawarehouse meaning Network availability and stability is at most important . Yet , Sad truth being around 30% of datawarehouse job errors happen due to Infrastructure issue and when it happens, often its serious quickly raising incident level to Critical if any important reporting is dependent. Hence Today’s Datawarehouses requires intelligent monitoring system on their available infrastructure resources .
 
2.4. Poor Data documentation and Lineage tracking :
One of Main features which most of BI product companies overlook is providing good Data lineage . One of the most complex and difficult work is to track where does this data originate and track down its complete travel as how an particular raw data got transformed into an actionable Insights. Often Data flows across various layers like Data Staging(DS), Operational Data Store(ODS) and Data Marts (DM) . One has to go through all data pipe lines individually to track down history of one Data attribute , so think about the complexity for Lineage of whole report.
3. Automated Datawarehouse Maintenance Design
 
I achieved my automation of Datawarehouse maintanence in 3 important steps
 
• Automation of Datawarehouse Scheduling with an Intelligent Framework and checker routine
 
• Automation of Datawarehouse Monitoring with Dataquality check using PowerBI Visualization
 
• Automated Data object relationship using Metadata information .
 
 
       
3.1. Datawarehouse Scheduling Automation
 
As Described before , In our Enterprise we used SAP Dataservices as prime ETL tool and Oracle as Datawarehouse database.
SAP Dataservices is one most robust and user friendly ETL tools I have worked on , Yet it lacked some capabilities when it comes to easiness of operations such as we cannot run a workflow or data pipeline seperately , it has to be encapsulated in a job . So lets say, if a big job comprising of 50 datapipelines get stuck in the middle , you have to restart the job from the start also there is no intelligent way for SAP dataservices to know when Job is failed and restart the job without human Intervention.
 
3.2. DataLoad Framework and Checker routine
 
For Segmented job running , we designed some thing called Dataload Framework (we called the table as Bods_status) .
Though we had around 4000+ datapipelines, we encapsulated all of them in 440 workflows which again got encapsulated in  84 jobs . So When any jobs starts, after running every workflows , flag was updated in the Bods_status table for that job and workflow . Suddenly if the job fails during execution of any workflow ,while restarting always bods_status table is checked and condition is taken to the job which was last failed based on the completion flag . This way automated recovery process was carried out .  
 

         Job
 

     WF
 

DFF
 
 
 
 
Figure 2 : Encapsulation of Jobs til Dataflow
 

 
Figure 3: How the Job Handling Framework works
 
 
Run Date
Job Name
Workflow Name
Dataflow Name
End Flag
Restart_Flag
Endtime
24.04.2019
Jb_1
Wf_1
Df_1
1
0
02:03:00
24.04.2019
Jb_2
Wf_2
Df_2
 
 
 
 
Table 1 : Dataservices Framework
 
Also same flag was used for dependency architecture , Lets say if Job B depends on completion of Job A , script at start of Job B checks for the completion flag on that particular day for Job A  else it waits based on defined time intervals.
 
Now, In case if a job fails More 02:00 AM and offcourse there is no human to monitor it , first chance to spot this failure and correct is at 8AM which business day starts . But , by then there is more chances of breaching SLA agreements . For this right time the jobs start at Midnight 12 AM , a Parallel Checker Job routine would also start and run in every 5 minutes iteration till the Last job of the day completes.
 
• Checker job refers to the same frame work table (BODS_STATUS) , loads the job name and compares it with Data services Meta data repository databases.
 
• It identifies if any job is failed and then execute the job again with the same parameter immediately . In case of any Infrastructure issues, Job will run successfully on restart . Once job restarted , flag will be placed in an same table on Restart_Flag.
 
 
• This will happen for all jobs in every 5 min iteration , in case if the job fails second time successively (ie, Restart_flag > 1) , that particular job is aborted , error log is copied from metadata and email being sent to Maintanence team.
 

 
Figure 4 : Consolidated  Architecture diagram for Automated Scheduling and Monitoring.
 
3.3. Data Quality Assesment Routine :
 
The gathering of metadata, referred to as data profiling(Naumann 2013),is a prerequisite for calculating specific  data  quality  metrics  of  an  information  system.  Although  a  dedicated  data  profiling  application like Metanome1could support the metadata extractionprocess, the focus of component (1) is mainly the calculation and storage  of DQA results.  Experiences from such tools,  especially concerning incremental and  continuous  data  profiling,  are  a  vital  starting  point  for  the  development  of  data  profiling  in  this component. Metadata  stored  in  the  DQ repository is  termed data quality  metadata(DQMD),  because  it supports  the  calculation  of  DQ  metrics  or can  be  directly  provided  DQ  ratings to  a  user. Storing  DQ metadata  is  also  of  great  advantage  for  performance-intensive  computations  like  the  identification  of functional dependencies(Naumann 2013).
The data profiling and data quality assessment component (1) enables  initial  user  input  of  domain-specific  information  and  the  specification  of  DQ  metrics  including their monitoring frequency.
4. Data Visualization :
 
When  everything works fine and all 4000+ data pipelines run at proper schedule and as per defined dependencies , then no
problem . Yet in case of any unforeseen problem as defined in sec 2 , multiple data pipe lines might fail .First thing , a datawarehouse maintanence person needs to know in the morning is total overview of the jobs and in case of any failures , how many data pipelines are directly impacted and how many has indirect impact (due to interdependencies) . This is also applicable for performance issues where data pipelines need not fail but run slower than usual.
 
In order to Visualize the holistic Job status and Issues, Metadata extracted from ETL and Database repositories , also from
Job Scheduler Framework . Key for this Visualization is that data extraction has to be done in real time with 2 to 5 min as buffer delay only if its unavoidable . This allows the Checker job to sense any failure as soon as possible ,correct and retrigger the jobs.
Latest metadata is transformed and loaded into Metadata factory which already has computed Metadata insights of the past. This gives us an oppurtunity to create Time series analysis , Heat Map , Identify Best performing and Worst performing jobs with comparison of the past.
 
Later these insights are loaded into any good Data Visualization tools (In my case , I used Microsoft PowerBI) .
Below I have given screen shot of the Monitoring Dashboard and its usage.
 
 

 
Figure 5: Data Model for Automated Monitoring Dashboard
 
 
Table Name
Details
Job run Status
Contains details like Job run status,starttime,endtime,any error, errorlog,server that job run upon.
Job Statistics
More aggregated table showing  details  as how many scheduled jobs and how many actual jobs run and its status.
Daily Table Runstat
Real time data on how many datapipelines run and how much left to be run
DataFlow Statistics
More detailed information on data pipeline,its sources, transformation and its performance statistics.
Dataquality Check
Consolidated Data quality information like Duplicacy errors, number of missing values. This table has customized DQ information of different tables
Data Dictionary table
Complete Data dictionary information collected from Metadata repository and Database.
 
Table 3 : Table definitions of Dashboard Datamodel.
 
Data Visualization Snapshots
This Dashboard is daily updated and deployed in PowerBI cloud service allowing user to access it as an app in mobile or pc anytime . Automatic refreshing option in PowerBI has been used to refresh this dashboard every 5 min there by giving near to Realtime information to Datawarehouse maintanence person.
Below , some snapshots of actual Dashboard has been given .
 

 
Figrue 6 : Latest Job Status Dasboard :- It gives holistic view across different business domains , How many are scheduled jobs and the split of  successfully executed , failed and Non executed jobs . This gives an general idea of Completion of Data loading for the day.
 
 

 
Figure 7 : Job Run analytics :- Gives in depth information of Job status , its performance information . Also , very good insights on Best and Worst performing jobs, Most Error Prone jobs and Most Error prone hours of the day . This dashboard contains historical information and thereby time series analysis is possible.
 

 
Figure 8 : In depth Job analytics : In depth information on a particular job . Its Job execution analysis in time series . Its previous heat map on failures and its dependent data load status .
 

 
Figure 8 : Data Quality Analytics :- Gives details on Duplicate data load customized to each table level and presented with split of Database . Also Incomplete Data analysis on choosen important tables is also given. This dashboard can be more customized with additional input like Null values on measures, Missing keys etc.
 
 

 
Figure 9 : Performance Analytics :- One of Interesting dashboard of this solution . Gives Performance Trend analysis from Job til Dataflow level . Search can be made on any particular Job and drill down to dataflow , there by identifying performance culprits among 4000 data pipeline in minutes. Percentage Disruption board shows any dataflows which deviates from its normal performance both on positive and negative side.
 

 
Figure 10 : Data Dictionary :- Both Datadictionary (to know about all objects being used in an Job ) and Data lineage (How an Table is created and data has flown right from Source system till Data mart is identified in this dashboard. Given any table name , it shows which Job, Dataflow used this table . If its used as Source, target,Lookup or in any transform . This dashboard is of immense help in times of postmortem findings on job failures and also impact analysis.
 

5. Success Stories :
Below I have listed some of the advantages we achieved with this automation project .
 
1. Datawarehouse maintanence staff resourcing reduced from 4 to 2 FTE (Full time Employees) , as now we require manual intervention only on level 3 issues and enhancement ,rest is automated.This gave big cost saving for the department.
 
2. Average Datawarehouse completion time was 10 hours from midnight which is shortened to 7 hours now. Thanks to 5 performance improvements tasks done with identification of improvement oppurtunities through dashboard.
 
3. Average SLA achieved monthly before Automation was 80% which means 6 days in a month we had SLA breach as manual intervention required to restart jobs. Not its automated and 3 months post implementation SLA improved to 95% .
 
4. Improved Data quality allowed us to bring him more trust from Management and Marketing department which relays on Data reporting.
 
6. Acknowledgements
Knut Erik Tjersen , Datawarehouse Manager ,Gjensidige Bank  : for his extended support in Design ideas and helping with good shell scripts in automated job triggers.
 
Alessandro De Paoli ,Datawarehouse Developer, Gjensidige Bank : for his support and help in Design discussion and testing of Dashboard.
7. References
[1] Ehrlinger, Lisa, 2017 October Internation Conference on Data Quality
 
[2]Naumann,F.2013.“DataProfilingRevisited,”ACMSIGMODRecord(42:4),pp.40–49