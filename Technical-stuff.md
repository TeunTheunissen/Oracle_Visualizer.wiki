The visualiser neads a file with the depency information in a comma seperated file.  
Below the contence of the data file 'Oracle_Visualizer/data/TestSet1_proc2func.csv'   

NAME,TYPE,REFERENCED_NAME,REFERENCED_TYPE   
TA1,PROCEDURE,TA11,FUNCTION  
TA1,PROCEDURE,TA12,FUNCTION  
TA1,PROCEDURE,TA13,FUNCTION  
TA1,PROCEDURE,TA14,FUNCTION  
TB1,PROCEDURE,TB11,FUNCTION  
TB2,PROCEDURE,TB21,FUNCTION  
...   
  
This file is an export of the following SQL statement:  

SELECT name, type, referenced_name, referenced_type   
FROM USER_DEPENDENCIES;   

NAME	        TYPE	        REFERENCED_NAME	 REFERENCED_TYPE  
---------------	--------------	---------------	 ---------------  

USER_DEPENDENCIES is a Oracle system view.  

