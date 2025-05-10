# Week of January 20th (Week 1)

## Progress

Brandon
* issue #12 Established regular meeting with sponsors completed
* issue #14 Background research and code review
* issue #11 Project proposal work

Jeremy
* issue #14 Background research and code review
* issue #11 Project proposal work

Yarah
* issue #13 Established regular meeting with faculty advisor completed 
* issue #14 Background research and code review
* issue #11 Project proposal work

## Problems
Brandon 
* clarify deliverables for issue #11 project proposal

*Jeremy
* clarify questions with initial code from sponsors in regard to issue #14 code review and background

*Yarah
* clarify objectives for issue #11 project proposal


## Plan
Brandon
* meet with sponsors to clarify deliverables for project proposal-issue #11

Jeremy
* meet with sponsors to clarify code for code review -issue #14

Yarah
* meet with advisor and sponsors to understand how approach project objective and establish project proposal -issue #11

# Week of January 27th (Week 2)

## Progress

Brandon
* issue #15 Made intro slide deck with question for advisor and sponsors
* issue #11 Proposal work 
* met with advisor and sponsors. Received good perspective and foundation to help with project proposal -issue #11

Jeremy
* issue #14 code exploration and background on relevant project github repos
* met with advisor and sponsors. Received good perspective and foundation to help with project proposal -issue #11

Yarah
* issue #14 code exploration
* issue #11 proposal work
* met with advisor and sponsors. Received good perspective and foundation to help with project proposal -issue #11

## Problems

Brandon
* define MVP and deliverables for issue #11 project proposal

Jeremy
* define what hurtles sponsors ran into in their attempt for code review and background comprehension - issue #14

Yarah
* define dataset for and project and understand code -issue #14

## Plan
Brandon 

* work on issue #10 complete documentation of deliverables for section 1
* choose tasks for deliverable section 1, create issues and work on them next week

Jeremy 
* work on issue #10 complete documentation of deliverables for section 1
* choose tasks for deliverable section 1, create issues and work on them next week

Yarah
* work on issue #10 complete documentation of deliverables for section 1
* choose tasks for deliverable section 1, create issues and work on them next week

# Week of February 3rd (Week 3)

## Progress

Brandon

*accepted/documented task for deliverable section 1 (issue #10)
*generated Antechamber and atom types for all sdf.files to determine data validity- issue #4
*generate basic data frame -issue #2

Jeremy

*accepted/documented task for deliverable section 1 (issue #10)
*determined starter tools for docker env -issue #1

Yarah

*accepted/documented task for deliverable section 1 (issue #10)
*data processing for sdf files and ingestion -issue #2

## Problems

Brandon
* need more information to determine best atom typing method -issue #2

Jeremy
* need to evaluate if laid out tools are sufficient for chemical representation -issue #6 

Yarah
* need to determine importance of different structural element in data set- issue #9

## Plan
Brandon 
*To help with issue #2 (initial data set) we are going to evaluate both atom typing methods then determine our best option  

Jeremy 
* plan to work through dataset to evaluate rdkit representations and then graphical representations for issue #6

Yarah
* After getting feedback from sponsors, work through dataset using clustering to evaluate initial dataset and clustering -issue #9 

# Week of February 10th (Week 4)

## Progress

* Brandon
Completed initial dataset (issue #2), Validation of data (issue #4), and working on modeling with random forest 

Jeremy
* Worked on issue #7 to investigate graph representation of molecules

Yarah
* worked on issues #5 and #9 by creating a file reader for molecule representations 

## Problems

Brandon
* Determine organization of repository #issue #15 (consult with sponsors)

Jeremy
* Determine how to categorize errors (consult with sponsors)

Yarah
* Determine how we want to implement OOP (consult with sponsors)

## Plan

Brandon
* Continue with model training and try XGboost for deliverable 2 Issues 

Jeremy
* Create issues for deliverable section 2 #issue 18
* Continue with issue #7 graph representation and work with Brandon to get a GNN running 


Yarah
* Work on clustering analysis and data intake of patterns

# Week of February 17th (Week5)

## Progress
Brandon
* Huge progress on issue #18 (begin ML prototype). Got random forest accuracy of 40% to double to 80%
* Converted relevant repo file to OOP issue #15
* redesigned featurization of atom typing

Jeremy
* Dockerfile completed- issue #1
* create issues for deliverable section 2 issue #18

Yarah
* File Type Ingestion and Ensure data consistency -issues #3 and #5 done.

## Problems
Brandon 
* Inquire about what predictions our model is getting incorrect issue #18
* Get feedback from peers and mentors

Jeremy
* Look into ways to improve model through GNN architecture  issue #19
* Get feedback from peers and mentors

Yarah
* Get feedback from peers and mentors

## Plan
Brandon
* look into github actions for better repo design #issue #20

Jeremy
* Investigate GNN architecture and try and implement issue #19

Yarah
* Work on google doc communication channel for project sponsors issue #27

# Week 6 Summary 

### Progress

- Brandon
  - Made pytest CI workflow for github actions issue #32
  - Created convolution graphs of RF results and misclassifications issue #34

- Jeremy
  - GNN first steps issue #21
  - GNN hyperparemeter tuning issue #24
  - GNN graph representations issue #7

- Yarah
  - Created a google docs to be shared with sponsors and mentor for more visability/communication. issue #27 done 
  - Creating a data pipeline to split, train and batch data. In progress. 

### Problems

- Brandon
  - Github enterprise doesnt support github acitons issue #32

- Jeremy
  - Need to learn all ways to validate training accuracy of model issue #19

- Yarah
  - Fix github push issue

### Plans

- Brandon
  - Implement ESP embedding for RD #38
  - Adapt RF atomic descriptors into graph representation #7

- Jeremy
  - Further investigate GNN architecture #19
  - Investigate embedding for GNN #23

- Yarah
  - Document the training pipeline and model usage instructions #22
  - Implement the data pipeline functions that we already have into the new data pipeline, check if we need to standardize/normalize anything, data scaffolding, help with graph representations for GNN.


# Week 7 Summary 

### Progress

- Brandon
  - Graph clustering work/improvement/research  issue #36

- Jeremy
  - Milestones and roadmap creation #42
  - GNN embedding steps #31

- Yarah
  - Data type pipline (cross validation / batching) #29
  - Data pipeline validation #29 in progress

### Problems

- Brandon
  - Working on finding best scaffold #74

- Jeremy
  - Improve embedding knowledge for implementation #31

- Yarah
  - Berkeley Github is not allowing her access (ssh issue) #43
  - RF model being trained is huge (22GB) #77

### Plan

- Brandon
  - Use research papers as guide for scaffolding and neighbor realizations #36

- Jeremy
  - Use espaloma github for more guidance on embedding #31

- Yarah
  - Talked to Dr. Barnes (mentor) about troubleshooting the issues she is facing, and fix her cross-validation model. #42

# Week 8 Summary

## Progress

Brandon 
* Found and fixed a data leak in our model where our labels were being used as embedding #78
* Explored some Ensemble model methods #70#

Jeremy
* GNN architecture investigation and trialing #19


Yarah
* Progressed on data pipeline with splitting and batching #22

## Problems

Brandon 
* Investigate splitting the model for atom typing in to atomic number specific models so that we aren't having misclassification of atoms. #71

Jeremy
* Need to work more on understanding MPNN architecture applied to chemical structure and test performance #66

Yarah
* There are some redundant data methods in the repository that need cleaning up #79

## Plan

Brandon 
* Train individual GNN type models for C, N, O, H, S, and P for a global ensemble model #71

Jeremy
* Work to get a MPNN functioning with accuracy above 95% #66

Yarah
* integrate data methods and remove redundant code #79

# Week 9 Summary 

## Progress 

Brandon

* Research/Exploration of Ensemble AN base models and pipeline. Idea being to train H, C, N, O, S, and other AN specific models
Research/Exploration of GNNs #73 
* Subgraphs representation of atoms & neighborhood #73
* In-depth investigation of the cross-category misclassification #82


Jeremy 
* Added Data logging function in our trainer class to store model results #80
* MPNN class/testing accuracy near 90% #66
* Ensemble method first steps #71
* Cuda pytorch geometric implementation #83

Yarah
*** Sick/in hospital this week**

## Problems

Brandon 
* exploring chemistry to identify why the model is misclassifying Hydrogen atom typings #85


Jeremy
* exploring chemistry to identify why the model is misclassifying Carbon atom typings #84

Yarah
*** Sick/in hospital this week**

## Plan

Brandon
* Use our convolution heatmaps to identify what atom typings are mismatched and why for Hyrdogens #85
* incorporate new electron fertilization for Hydrogens to help with missmatching #87

Jeremy
* Use our convolution heatmaps to identify what atom typings are mismatched and why for Carbons #84
* Add miniaturization for carbon atoms between rings #86

Yarah
*** Sick/in hospital this week**

# Week 10 (spring break)

# Week 11 Summary 

## Progress 

Brandon
* Created new D-MPNN getting 99.5% accuracy issue #89
* Collapsed single/double bond pairs of conjugated system issue #82

Jeremy 
* Rough draft of Progress Assessment for 282b issue #90

Yarah
* Researching Penalty functions #92
* First draft of Final Draft issue #93

## Problems

Brandon 
* Find a way to visualize what/how the model is learning issue #91

Jeremy
* Need to clean up github issues that have been rendered obsolete because success of alternative recent methods #96

Yarah
* Find a way to implement negative reinforcement for model issue #92

## Plan

Brandon
* Research ensemble methods issue #70

Jeremy
* Work on hyper parameter tuning and leaning rate decay issue #95

Yarah
* Research Hierarchical classification issue #94


# Week 12 Summary 

## Progress 

Brandon
* User interface and repository guidance improvement to show output of model. issue #60

Jeremy 
* Implemented learning rate decay and Hyper parameter tuning. issue #95

Yarah
* created readme and doc strings for repository files to enhance user understanding. issue #61

## Problems

Brandon 
* We have about 26 misclassifications left, our model is getting 99.8% accuracy. These misclassifications have to with 4 bonded Nitrogen molecules with a positive charge. So we need to investigate our aromatically and ring featurization with respect to some rare N and S. issue #100

Jeremy
* Sponsors suggest we use stratified (distributed) test/train split, so we are going to use tanimoto molecular similarity to determine how we should arrange test data. issue #73

Yarah
* SPICE data set sponsors want us to test on is very large 37gb so we need to distill it. issue #99

## Plan

Brandon
* Work on github repo usability and overhaul some guidance with examples of how to run code. issue #63

Jeremy
* Work on aromatically and ring featurization to reduce misclassification using new features that specify when a ring has a N or S or have a positive charge. issue #100

Yarah
* Work SPICE dataset exploration and running it with model. issue #99
* Work on final report draft. issue #59

# Week 13 Summary 

## Progress 

Brandon
* major factorization of repository to allow for more visualization #91 and misclassification identification #82 as well as graph analysis #80

Jeremy 
* worked on issue parameter search using gird search issue #95
* worked on stratification of dataset based on molecular fingerprint issue #73


Yarah
* project assessment finished and turned in for chem_282b issue #90
* Made a script to take in high five format like SPICE dataset issue #99

## Problems

Brandon 
*  misclassification logic of model still unclear issue #82

Jeremy
* tried Nitrogen ring featurization for 4 bonded positive atoms but then lost accuracy elsewhere. issue #100
* Grid search wasn't trained as well as I believed so results were not as viable when tested on full model issue #95

Yarah
* SPICE dataset we want to test our model on is so large its taking days to download so Yarah is going to work on going somewhere for faster download time # issue #99

## Plan

Brandon
* keep working on analysis and graphing for final report/ppt #80

Jeremy
* Work on docker file with necessary libraries and dependencies #102

Yarah
* Work on final report draft issue #93

# Week 14 Summary 

## Progress 

Brandon
* completed more model visualizations functions and restructure issue #91

Jeremy 
* worked on dockerfile, virtual environment, and dependencies issue #102

Yarah
* Final report completed issue #93

## Problems

Brandon 
*  working on investigating misclassifications, looks like our model is identifying molecules better than our ground truth issue #82

Jeremy
* need to figure out best guide for library worklfows issue #63

Yarah
* Working to ensure readmes are up to date issue #64

## Plan

Brandon
* looking into SPICE dataset further issue #99

Jeremy
* add example/tutorial workflows to repo issue #63

Yarah
* Work on presentation issue #104


# Week 15 Summary (final week) 

## Progress 

Brandon
* SPICE dataset tested #99
* tutorials for git repo completed issue #63
* misclassifications investingated and shown to be issue with ground truth and not model #82

Jeremy 
* docker, test, and environment setup completed issue #62

Yarah
* Presentation slides finished issue #104

## Problems

Brandon 
* Need to pack repo or transfer to sharable format #108

Jeremy
* Need to close last issues once completed #109

Yarah
* Work on getting timing down for team final presentation #107

## Plan

Brandon
* Hand over repo to sponsors #108

Jeremy
* Clean up and finalize repo issues and project managment #109

Yarah
* Present final slides #107