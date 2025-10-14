This is the home page of the course **ASM: Applied Statistical Modeling**.

Please use the right-sidebar to navigate the pages of interest.

**Instructors**: 
- Prof.ssa Chiara Seghieri (chiara.seghieri@santannapisa.it), 
- Claudio Mazzi (claudio.mazzi@santannapisa.it) 

**Language**: English

**Duration**: Nov-Dec 2025, 20h.

**NOTE**: The course has limited seats; potential students from the PhD in AI should send an email to Prof.ssa Seghieri ([chiara.seghieri@santannapisa.it](mailto:chiara.seghieri@santannapisa.it)) to register for the course.

**Description**: The course aims at providing students with a methodological and applied background on statistical models for analysing data with different types of response variables. The course has a practice-oriented approach with applications in the context of social sciences and practical examples using R software. The course focuses on linear regression, generalized linear models for binary, ordinal, and count responses, and multilevel models.
The course assumes prior knowledge of the foundations of Probability and Inferential Statistics (point estimates, confidence intervals, and hypothesis testing).

**Materials**: 
Statistics / David Freedman, Robert Pisani (et al.), a copy is available at the Sant’Anna
library.<br/>
Lohr, S. L. (2021). Sampling: design and analysis. Chapman and Hall/CRC.<br/>
James, Gareth, et al. An introduction to statistical learning. Vol. 112. New York: Springer, 2013.<br/>
Slides and other support materials for this course will be made available through this repository; see links in the right-sidebar.

**Attendance**:
We expect lectures and practicum sessions to be held in person.

**Evaluation**
Evaluation will be based on oral examination of the group project work.



**Prerequisites**: A working knowledge of probability and descriptive statistics.


***


# SLIDES, CODES, AND OTHER MATERIALS

### Class 1: Introduction
* [Introduction to Applied Statistical Modelling](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/1_Statistics_introduction.pdf): General information about the course, final exam, and introduction on the theoretical statistical background

### Class 1-2: 
* [Slides on Linear Regression](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/2_Linear%20Regression.pdf)

* Exercise on R: 
    * [Linear Regression Toolkit](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/1_Linear_Regression_Toolkit.pdf)
    * [Walmart Database for assignment](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/47589f290cb2145fdbfea7889f298a89135a2a7d/ASM/Walmart_Sales.csv) - [Walmart columns description](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/Walmart_col_description.pdf)
    * [Assignment](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/dd7d97a9f21940b95aa1b6c26b1a5b539f91f7bc/ASM/EX_1_2_Linear_regression.R)
: Commented R file to perform complete Linear Regression Analysis on the Walmart database. | [Final Script](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/1_Linear_regression_walmart.R)

### Class 3-4: 
* [Slides on Generalized Linear Models](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/3-GLM.pdf)

* Exercise on R: 
    * [GLM Toolkit - 1](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/2_GLM_Toolkit_1.pdf) | [R-Studio file](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/2_Ex_LogitProbit.R)
    * [Spotify Database for assignment](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/balanced_spotify_data.csv) - [Spotify Database description](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/spotify_doc.pdf): Data were scaled and balanced to provide better performance in the regression model. | [Original Spotify db](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/spotify_data.csv)
    * [Assignment](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/2_Ex_LogitProbit.R)
: Commented R file to perform complete Logit, Probit, Ordinal Logit, and Multinomial Logit Analysis on different databases.

### Class 5: 
* [Slides on Ordinal Logit](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/5_ordinalogit.pdf)

* Exercise on R: 
    * GLM Toolkit - 1: Reference and assignment on Ordinal Logit are the same of GLM Toolkit 1 (Class 3-4)

### Class 6: 
* [Slides on Poisson Regression](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/6-poisson.pdf)

* Exercise on R: 
    * [GLM Toolkit - 2](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/3_Generalized_Linear_Model_Poisson.pdf) | [Script: GLM Toolkit - 2](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/R_Toolkit_GLM_2.R)
    * [NYC Bicycle Database for assignment](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/NYC_bicycle.csv) | [Documentation](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/doc_NYC.pdf)
    * [Assignment](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/Assig_Poisson.R)
: Commented R file to perform complete GLM Analysis (Poisson and overdispersed Poisson) on different databases.

### Class 7: 
* [Slides on Multilevel Analysis and Random Effects](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/7_multilevel%20models.pdf)

* Exercise on R: 
    * [Multilevel Toolkit](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/4_Random_Effects.pdf) | [Multilevel Toolkit Script](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/4_Toolkit_MLE.R)
    * [Database](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/nlschools.csv) | [Documentation](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/MULTI_lang_doc.pdf)

### Final Exam 
We suggest using the database at the link below for your final project. It is an ISTAT database concerning the lifestyle and health habits of a sample of Italian households. The database covers the period from 2015 to 2021.
* [Database CSV (ZIP)](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/ISTAT_db.csv.zip) | [Documentation (ZIP directory)](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/DOC_ISTAT.zip) | [Labels](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ASM/etichette_data.xlsx)

### Toolkit Database
* At this [link](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/wiki/Datasets), you will find all the databases covered in the different toolkits, along with the corresponding documentation. The directory also contains other databases that you can use to practice your skills or prepare your project for the final exam.