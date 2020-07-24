Welcome to the com.castsoftware.uc.stratus-vos-cobol.qr wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license



# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides a set of specific custom quality rules for `Stratus VOS COBOL` applications running on Stratus Technologies fault-tolerant computer systems.   

<a name="situation"></a>
# In what situation should you install this extension?
When your COBOL application is built for `Stratus VOS` operating system, using  Stratus VOS COBOL compiler.
In other cases, this extension has no purpose and should not be deployed.


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 7.3.6 to 8.3.25, and will be also in future versions.   
It relies on MAv2 (as of v1.2.0).     

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 and CSS3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions

Perform a normal Mainframe Analyzers source code delivery and analysis for the COBOL part.   
However, a light preprocessing may be required, depending on the code style of your application.   You can find in **TOOLS folder** sample **preprocessors** that adapt the syntax to cope with the standard COBOL analyzer. You can adapt it or take inspiration from this code used in 2015 on AIP 7.3.6 and before.  It only changes the comment character (//) for (*).   
The “full” script is the one called “StratusProcessor.groovy”, but it does more stuff, like changing the extensions of the files.    
   

In CMS , uncheck the default option **Platform: IBM z/OS**, at the Analysis Unit level, or Application level, or Technology Level, depending on the context.      
As a result, the Stratus VOS COBOL Analysis will run with the following options (as seen in the Analyzr's log):    
Source Code in Free-Form Format : 		1  
Source code can be placed beyond column 72 : 	0  
Exclude copybook files : 			1  
Column of Indicator Area : 			7  
Use source file name for programs : 		0  
Column for Indicator Area : 			1  
Analysis Unit description :    
Platform: IBM z/OS : 				0       (default option unticked)  
 

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
MAv2 will add specific properties to objects, when count of pattern > 0.

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:
MAv2 log    
DSS_HISTORY : snaspshot local computation


<a name="expect"></a>
# What results can you expect?
New quality rules will be computed and integrated in the AIP Dashboards.

<a name="rules"></a>
## List of quality rules
### List of quality rules - per technical criteria

| 61004       | Architecture - OS and Platform Independence                                                   | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2667140     | Stratus VOS COBOL: Avoid using literals in assignments (hardcoded values)                     |
| 2667140     | Stratus VOS COBOL: Avoid hardcoded network resource names                                     |

| 61014       | Programming Practices - Error and Exception Handling                                          | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2667580     | Stratus VOS COBOL: Avoid unchecked return code (error_code) after s$open subroutine call      |
| 2667582     | Stratus VOS COBOL: Avoid unchecked return code (error_code) after s$seq_write subroutine call |
| 2667584     | Stratus VOS COBOL: Avoid unchecked return code (error_code) after s$read subroutine call      |

| 61017       | Documentation - Naming Convention Conformity                                                  | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2667360     | Stratus VOS COBOL: program naming conventions - forbidden prefixes                            |

| 61018       | Efficiency - Memory, Network and Disk Space Management                                        | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2667540     | Stratus VOS COBOL: Free allocated memory ASAP                                                 |
| 2667542     | Stratus VOS COBOL: Close connection ASAP                                                      |
| 2667544     | Stratus VOS COBOL: Avoid usage of s$connect_vm_region                                         |
| 2667546     | Stratus VOS COBOL: Avoid usage of s$connect_vm_region2                                        |
| 2667548     | Stratus VOS COBOL: Avoid usage of memory management subroutines                               |
| 2667550     | Stratus VOS COBOL: Detach port ASAP                                                           |

| 66068       | Efficiency - Expensive Calls in Loops                                                         | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2667530     | Stratus VOS COBOL: Avoid calling s$call_server inside a loop                                  |
| 2667532     | Stratus VOS COBOL: Avoid calling s$msg_send inside a loop                                     |

| 66069       | Programming Practices - Unexpected Behavior                                                   | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2667760     | Stratus VOS COBOL: Avoid declaring variable as COMP-1                                         |


<a name="KnownIssues"></a>
# Known issues

- a couple of false positives for QRs computed with the basic logic induced by MAv2 metric count.    
see (internal link) https://confluence.castsoftware.com/display/WwSEs/Stratus+VOS+COBOL+custom+rules+package+feedback+june+2015+and+enhancement+possibilities

<a name="Limitations"></a>
# Limitations and potential enhancements

- properties set by MAv2 : move to SDK-based extension would be a plus : this is a Work In Progress (started at least), see the Python module delivered.    
- Standard quality rules to disable:   (could be set in the Master Files, never done...)   
Some diagnostic rules must be disabled because they concern IBM zOS platforms, so not applicable to Stratus VOS :   
Avoid using HANDLE ABEND   
Avoid using HANDLE CONDITION  
Avoid using IGNORE CONDITION   
Never access an IMS segment with an access mode not authorized in the PCB   
Avoid incompatible file accesses in cobol programs and DISP clauses in JCL   
Never use non compatible statements with the CICS environment   
Avoid using SORT   


<a name="RNs"></a>
# Release Notes

## Version 1.0.1 Release Notes  
* 2015   
* Developed with AIP 7.3.6
* Delivered to specific customer in Spain    

## Version 1.2.0 Release Notes  
* July 2020
* package duplicated from 2015 work for specific customer in Spain    
* packaging : pck for metric tree and stored procedures             
* Tested (end to end, on a small application of 30 programs) on AIP v8.3.25

## Version 1.2.3 Release Notes  
* July 2020
* Added a sample preprocessor in TOOLS folder   . As such it is inactive and must be used, if needed, manually or in Tools Before Analysis.   