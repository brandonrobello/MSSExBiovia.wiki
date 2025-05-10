# Week 1 Notes 

## Roles Established
* Brandon Robello - Time Keeper
* Jeremy Millford - Scrum leader
* Yarah Khoury - Note Taker

This week, we reviewed background information about our project to better familiarize ourselves with the topic and finalized the weekly meeting schedule with the sponsors, mentor, and team.

Team meeting: Monday 9:00AM PST <br>
Mentor meeting: Thursday 9:00AM PST <br>
Sponsors meeting: Friday 11:00AM PST

Key Topics Discussed During the Team Meeting: 

Considered using Coda or Notion for project management and documentation. We decided on exploring notion during the coming week so we can make a decision. 

Discussed edits to the initial proposal that we had written, including whether to include team member information (roles and backgrounds).

Explored what the MVP (Minimum Viable Product) should look like at the end of our project: a GNN model that is as accurate as we can get it. 

Considered creating a Gantt chart to outline the project timeline.

Reviewed the time tracker created by Brandon and explored ways to create modifications to better suit team member activities during the week.

Created a folder in Biovia-1 on bCourses to store all project files in one accessible location.

Discussed what we would share with Dr. Barnes and the sponsors by the end of the week.


Action Items for the Week:

GitHub Wikis: Each team member to document their responsibilities.

Draft Proposal: Incorporate feedback and address edits discussed during the meeting, and submit. 

Background Research: Gain familiarity with key project topics and tools, including:
Notion and Gantt chart creation.
Graph Neural Networks (GNNs).
Reviewing relevant machine learning materials from our previous course work (e.g., ML homework).

---------------------------------------------------------------------------------------------------------

# Week 2 Notes

### Team Meeting Notes 
Monday 9:00AM PST <br>
Attendees: Jeremy Millford, Brandon Robello, Yara Khoury<br>
Note Taker: Yara Khoury<br>

Main discussion points: 
- Pros and cons of Notion vs. GitHub Projects were discussed:<br> 
Notion: Recommended by our sponsors, more user-friendly ui.<br>
GitHub Projects/Issues: integrated into our codebase, could be better for issue tracking throughout the project since we can link the issues.<br> We decided to experiment with both and wait to see which one would be used for grading for our capstone class. 

- Discussed and edited the Project Proposal Draft that was due on Wednesday of that week. 

- We also talked about what are the goal that we aim for as far as our MVP: our end goal is to build a Graph Neural Network model for atom typing with the highest accuracy possible.



- Divided the tasks and role assignment for the early deliverable (1: Data Interface Library) <br> 
Brandon: Set up a development environment with Docker for consistency.<br>
Jeremy: Implement functions to convert molecular structures into graph representations using RDKit.<br>
Yara: Write a script to read and validate molecular files (e.g., SDF, MOL2, PDB, XYZ).<br>

- Our next steps & deliverables
Refine project proposal and submit final version.<br>
Set up GitHub Issues for task tracking.<br>
Complete first draft of dataset preprocessing scripts.<br>
Conduct background research on the project individually (read espaloma research, look into GNNs from previous classes..)


### Mentor Meeting 
Thursday 9:00AM PST <br> 
Attendees: Dr. Barnes, Jeremy Millford, Brandon Robello, Yara Khoury<br>
Note Taker: Yara Khoury<br>

We had our first meeting with our mentor, Dr. Taylor Barnes, where we provided an overview of our project and discussed key next steps.<br> 

The main takeaways from our discussion were:<br> 

- Data Access: getting a suitable dataset for training is a top priority. Ideally, we aim to gain access to the Espaloma dataset or a comparable high-quality dataset. We would need to ask the sponsors for that during our meeting them. <br>
- Beyond Atom Type Matching: Dr. Banres highlighted the idea that our goal might not just be to train a model that correctly predicts atom types, but to ensure that the predicted types lead to accurate molecular simulations. This means that some atom type mismatches may not significantly impact the final results. <br> He instructed us to ask the sponsors whether this model will be delivered to users outside the company or not, and whether they allocate more importance to the atom typing being accurate or to the simulations running more efficiently. <br>
- Handling Critical Mismatches: If certain atom type mismatches cause major issues in simulations, we may explore retraining Espaloma with a focus on heavily weighting certain atoms at a time in order to improve predictions for critical cases. <br>
- Error Analysis Approach: After we complete the previous step (handling critical mismatches), we would need to determine which mismatches matter the most. <br> We discussed some of the ways we could do that and decided that we will analyze label mismatches by comparing correctly matched types against incorrect ones and evaluating the impact of each on the overall simulation accuracy at the end. <br>

### Sponsor Meeting<br> 
Since we have our second meeting with the project sponsors today, after the Wikis are due, these notes will be added into next week's notes instead of this one. That applies for all the upcoming weekly notes. <br>
However, to prepare for our first meeting with our sponsors after they have introduced us to the project, we have put together a PowerPoint presentation with key questions and updates to guide the discussion, including the following: 

- Whether it would be possible for us to get acces to the Espaloma Dataset, and whether it is the best dataset to use for training our model.<br> 
- Whether atom typing should be continuous or discrete. <br> 
- Whether it is okay to use GAFF to validate our atom typing results. <br> 
- We shared what we think our MVP needs to be and asked for feedback/expectations. <br> 

---------------------------------------------------------------------------------------------------------

# Week 3 Notes 

Progress Update and Meetings Summary

### General Update: 
So far we have cleaned and preprocessed molecular data by filtering invalid structures (ZINC.sdf)
Implemented an SDF file reader, and tested the validity of the data interface.
Generated antechamber atom types for all ZINC.sdf, generated basic dataframe, saved as JSON file
Loaded both Antechamber and Parm@FROSST atom types and create a comparative analysis table.

### Meeting with Dr. Barnes (Mentor Meeting)
In our meeting with Dr. Barnes, we discussed key challenges in atom typing and our ML approach:

Handling Ambiguous Atom Types:

Sponsors indicated that no human manually assigned these atom types, leading to potential ambiguities.
We should investigate if there is a preference for specific classifications or if multiple valid classifications exist.
A reasonable approach would be to consider the union of classifications to account for ambiguities.
Graph vs. Chemical Embeddings for ML Inputs:

Dr. Barnes recommended we experiment with both approaches to determine the most effective representation.
We will first try training without graph embeddings, then introduce them and evaluate performance improvements.
Clustering Validation:

We need to check whether clustering validation techniques were used in prior research.
Espaloma did not perform any formal validation of its clustering, so it may be valuable to compare clustering behavior with and without our ML approach.


### Meeting with BIOVIA Sponsors (Last Friday’s Meeting - Will include this Friday’s meeting in the notes for next week since the meeting is scheduled after the notes are due)
Friday 11:00AM PST <br>
Attendees: Dr. Reed Harrison, Dr. Rohith Mohan, Dr. Taylor Barnes, Jeremy Millford, Brandon Robello, Yara Khoury <br>
Note Taker: Yara Khoury <br>
Our second meeting with the sponsors provided important clarifications and next steps.

Some of the things discussed: 

Espaloma claims to accurately reproduce atom types, but our sponsors’ attempts to replicate results showed inconsistencies. Errors were larger than expected, indicating potential issues with the clustering approach.

Atom typing must remain discrete, not continuous.
This supports our plan to use Espaloma’s embeddings but train a separate ML model for classification.

Validation Focus on GAFF:
Since GAFF has a well-supported Python API, we will use it for benchmarking and validation.
Atom typing results will be compared against GAFF and CGenFF.

Defining a Quantifiable Success Metric:
We informed Dr. Barnes that since no predefined industry metric for atom typing accuracy exists, sponsors suggested we aim to improve upon Espaloma’s reported error rates.

Dataset Splitting Strategy:
We will begin with a random 80-10-10 train/validation/test split.
Later, we will refine the split based on chemical scaffold diversity.


### Team Meeting & Project Management Decisions

During our team meeting, we finalized project management strategies and assigned detailed deliverables with a due date of February 14th:

Project Management Approach
We explored Notion for tracking tasks but decided to use GitHub Issues & GitHub Projects instead.
This allows us to track issues directly within our codebase and maintain streamlined collaboration.

Deliverables & Task Assignments (Due February 14th)

Deliverable 1: Data Interface Library

Jeremy:
Set up a consistent development environment using Docker.
Implement chemical descriptor calculations (e.g., hybridization, aromaticity).
Convert molecular structures to graph representations using RDKit.

Brandon:
Generate atom types using GAFF and compare them to Parm@FROSST results.
Validate the correctness of molecular data after loading.

Yara:
Write a script to read molecular file types (e.g., SDF, MOL2, PDB).
Preprocess molecular data to ensure consistency (e.g., remove invalid entries).
Test the data interface library using small sample datasets.


### Challenges & Issues Faced This Week
Limited time due to CS267 homework made it difficult to allocate full attention to meet synchronously more than once and work together on project management in github. 
Setting up SSH access for the Berkeley GitHub account took longer than expected, delaying code contributions.

Next Steps

Prototype Development:
Implement randomforst/XGBoost
Implement a simple GNN model (e.g., GCN, MPNN) to validate a workflow.
Try to Identify bottlenecks in data processing and modeling.


---------------------------------------------------------------------------------------------------------------------------

# Week 4 Notes

Some of the main issues we have faced this week and how we resolved them: 

- The AnteChamber code was running very slowly: we split the data into 5 smaller ones and ran it parallel since the antechamber only uses one core. 
- The data interface code crashed constantly: we edited the scripts to check for the NONE molecules (RDKit labels corrupt or invalid molecules as none) and instead of crashing it logs a warning. 
 
### Sponsors Meeting (Friday, 7th at 11:00 AM PST)

During our meeting with the sponsors, we updated them on the progress we made in week three and asked them a few questions to better understand how to proceed. 

In regards to molecule clustering, we need some information to be able to know where to start and what would be a good resource to check. The sponsors recommended Datamol for clustering, and shared with us the respective documentation available at [docs.datamol.io](https://docs.datamol.io/).<br>

Dataset Diversity: The Parm@Frosst dataset is already diverse and could be considered for training as it represents a broad range of molecules. It is okay to use it for our preliminary RF model. <br>

Hybrid Approach to train the model using both descriptors and learned graph embeddings. In their opinion it is worth trying. They mentioned that the normalization of descriptors is the most crucial step (e.g., Espaloma uses continuous values, while one-hot embeddings require normalization).

Whether we should create Docker Images: A good idea if time permits, but not a priority.<br>

Cluster Validation Techniques: Hard to define a perfect validation method.<br>

If clustering is based on elements, overrepresentation of certain atoms (e.g., carbons in organic molecules) is expected. Scikit-learn metrics (e.g., silhouette scores) and visual validation (2D representations) are useful. Force Field Consistency: Rerun GAFF - Parm@Frosst to check consistency in atom typing. GAFF type is sufficient if results are stable.

Performance Issues: The code is slow due to AnteChamber using a single core. A proposed solution is splitting the dataset into five parts and running scripts in parallel.

Other Topics Discussed and Resources Shared: 

- Pat Walters' Blog: Insights on dataset splitting and clustering: [Practical Cheminformatics](https://practicalcheminformatics.blogspot.com/2024/11/some-thoughts-on-splitting-chemical.html).

- MolSSI Project Structuring: Useful GitHub repo for project setup (Cookiecutter template).


### Team Meeting (Monday, 10th at 9:00 AM)

Meeting notes and discussion topics: 
- MolSSI Template: Based on the sponsor's recommendation we uploaded a cookiecutter template in the private GitHub repository. We went over it to start exploring it together. 

- Progress Updates: Shared script snippets and discussed completed tasks.

- Technical Assistance: Helped Yara install a second SSH key.

- Molecule Reading Script: Decided to expand our data interface to support MOL, MOL2, PDB, XYZ, and SDF formats (compared to SDF files only). 

- Brandon explained his Random Forest Model (RF) Results: 43% accuracy using 15 RDKit atomic features and PCA-transformed data. Showing feasibility of ML-based atom typing (random assignment only achieves 2% accuracy).

- Project Management: Improved note-taking practices, and set internal deadlines for submitting wikis. 


### Mentor Meeting (Thursday, 13th at 9:00 AM)

Meeting notes and topics discussed: 

- Data Interface Library Update: Now supports SDF, MOL, MOL2, PDB, and XYZ file formats. Addressed issue of crashing due to invalid molecules by implementing logging instead of direct printing. Logs warnings instead of stopping execution, aiding debugging.

- Force Field Comparison: GAFF, GAFF2, Parm@Frosst comparison revealed that Parm@Frosst has significantly fewer atom types (17 vs. >50).

- Random Forest Model: Results suggest potential for machine-learning-based atom typing. Further refinement required.

Questions we had for Dr. Barnes: <br>

- MolSSI Cookiecutter: Is this the best approach for structuring our project?<br>
Dr. Barnes mentioned that while yes Cookiecutter would be a good template, this would be a great question to ask the sponsors as well, as the structure of our project will depend on a lot of factors, including whether the project will be distributed to clients and customers or used internally. Some important takeaways from this discussion included Python's use of Sphinx for documentation, generating HTML automatically. We also brushed on different file formats highlighting setup.py, which was standard, and pyproject.toml, which the trend seem to be moving toward. 

- Best Practices for Logging Outputs: What standards should we follow?<br>
Logs are essential but should not store unnecessary intermediate results.
Minimum requirement: Basic CI tests to ensure functionality upon code pushes.

- Modular Code Transition: How can we best implement OOP and modular coding practices?<br>
 OOP is very useful but often overused in academia. Not everything needs to be in a class.

- File Format Support: Should our script support additional molecular formats such as SMILES?<br>
This is also a question that the sponsors are more suited to answer, but what we have so far seems enough. 

- Thoughts on Containerization. <br>
Dr. Barnes thinks the Sponsors are not focused on containerized deployment, as it would be more relevant for a project with complex dependencies, less so for Python-based projects.

### Our next steps: 
- Clustering and EDA: Scaffolding/Substructure and Graph embedding.s 
- Prototype Development: Train additional Baseline models (XGBoost) on clustered datasets.
- Implement a simple, preliminary GNN model (e.g., GCN, MPNN) to validate a workflow.

---------------------------------------------------------------------------------------------------------

# Week 5 Notes

### General Updates 
- Transitioned code from Jupyter notebooks (ipynb) to an OOP and modular implementation. 
- Developed base classes for Dataset, Featurizer, and Model.
- Implemented Random Forest (RF) using the base classes.
- Progress on metrics implementations and setting up PyTest/GitHub Actions to ensure correct behavior with push/pull requests.

### Mentor Meeting Notes 
Thursday Feb 20th at 9:00AM PST <br>
Attendees: Dr. Taylor Barnes, Jeremy Millford, Brandon Robello, Yara Khoury <br>
Note Taker: Yara Khoury <br>

Shared with Dr. Barnes the updates we have so far, including the following details regarding the new X featurization: <br>
Features Used: <br>
- RDKit descriptors: Atomic Number, Formal Charge, Number of Hydrogens, Aromaticity, Number of Bonded Neighbors, Hybridization.
- Replaced PCA with relative distance features: Distance to center of mass, three closest neighbors, and minimum distance to the closest neighbor. <br>
- Results: <br>
6327 molecules processed (from an initial 7535 in ZINC).<br>
Achieved >80% accuracy in predicting 77 GAFF2 atom types.<br>
Dataset split 80/20 for training/testing with 100 estimators.<br>

Key Discussion Points: 

- PCA & Featurization Analysis:<br>

We calculated distances based on the center of mass and nearest neighbors.<br>
Concern: Would molecular conformations (e.g., long-chain molecules folding over themselves) affect our featurization?<br>
Resolution: Most of our dataset consists of aromatic rings, so this shouldn’t be a significant issue.<br>

- Accuracy Analysis in RF Model:<br>

Dr. Barnes asked: Is there a correlation between atom types and accuracy?<br>
Our observations:<br>
- CD (specific atom type) is often incorrectly predicted.
- CC and NC have a 50/50 misclassification rate.

Dr. Barnes suggested that we need to analyze whether atom types are being confused with each other or if the model is mispredicting them entirely.<br>

- Collaboration & Workflow Improvements:

Encouraged us to make project resources easily accessible for the whole team.<br>
Continuous Integration (CI) Setup: Ensures transparency and accountability.<br>
GNN Implementation: No strong preference; we can experiment as needed.<br>

- GitHub Project Management Tips:
Use labels and tags to categorize tasks.<br>
Link issues to specific project board items.<br>
Best practice: Use "solves #X" in commits to reference issue numbers.<br>


### Meeting with Sponsors 

Friday February 14th at 11:00AM PST <br>
Attendees: Dr. Reed Harrison, Dr. Rohith Mohan, Jeremy Millford, Brandon Robello, Yara Khoury <br>
Note Taker: Yara Khoury <br>

Main Discussion Points: 

 - Expanding Molecular File Support:

We were concerned whether our script should support more molecular file formats (e.g., SMILES)? <br>
Response: SDF and MOL2 are the most important, adding more is not a priority.<br>

- Parm@Frosst Atom Types Validation:
Are the 17 atom types listed for Parm@Frosst correct?<br>
Pending verification.<br>

- Code Structuring & Best Practices:

  - MolSSI Cookiecutter Templates:
  Sponsors support using cookiecutter templates but are open to a customized approach.<br>
  - Logging Best Practices:
  Log outputs into a file for debugging.<br>
  - Ensure assumptions are checked before proceeding in code (e.g., verify if required files exist before execution).
  - Save trained model weights to avoid retraining.

- Modular Code Design & Reference Packages:
  - Recommended looking at Scikit-Learn for inspiration on structuring functions and classes.

- Use of Molecular Fingerprints:
  - Sponsors do not recommend molecular fingerprints because they capture entire molecules rather than individual atoms.
  - Alternative Approach: Use atom embeddings and manually crafted atomic features.

- RF Model Performance Analysis:
  - Accuracy alone will not be enough, we also need to analyze the following:<br>
    - Which molecules the model performs well on.<br>
    - Whether results are biased toward specific compounds.<br>
    - How well the model generalizes across different chemical spaces.<br>
    - Solution: Stratify training set based on chemical diversity.<br>

- Training Set Considerations:

  - Include molecules that show diverse conformations, not just diverse structures.
  - Avoid conformer-dependent features for now to keep the model simple.

- Feature Engineering & OpenFF Insights:

  - OpenFF suggests useful atomic features, including:
  Formal charge<br>
  Hybridization<br>
  Ring size<br>
  Atom connectivity<br>
  Atomic element properties<br>
  - We should consider bond-based features and graph connectivity.

- Dataset Selection Strategy:

Start with well-maintained molecules, then expand to challenging molecules later.
Our initial focus should be to achieve high accuracy on a clean dataset before introducing more difficult cases.

### Team Meeting Notes

This week our team met twice; the first meeting occured on Monday 17th 9:00PST, and the second meeting on Thursday 10:15 AM PST. 
Attendees (for both meetings): Jeremy Millford, Yara Khoury, Brandon Robello. <br>
Note Taker (for both meetings): Yara Khoury <br>

Notes from the first meeting: 

During this team meeting, we started planning our second deliverable: <br>
Deliverable 2: Library for Training ML Models.<br> 
We divided it into smaller tasks and discussed how we were going to assign them. <br>

Assigned Subtasks for Deliverable 2 Are as Follows:
- Build interface to load molecules into RF/XGBoost.
  - Brandon
- Implement a simple GNN model (e.g., GCN).
  - Yara and Jeremy
- Create a training pipeline for data splitting, loading, and batching.
  - Yara
- Develop methods to generate latent embeddings for atoms.
  - Jeremy
- Write scripts for hyperparameter tuning (e.g., learning rate, number of layers).
  - Jeremy
- Implement ML readout analysis.
  - Jeremy

We also dicussed our project management and workflow processes and came up with some new strategies. <br>
We explored the different branches of our project, and agreed on a process of pushing each task to a private branch before merging.<br>

We spent the remaining time of our meeting working on the leadership class assignment that was due that night.<br>

Notes from the second meeting: 

Our second meeting occured right after our meeting with Dr. Barnes. <br> 
During this meeting we discussed the recommendations that we received from Dr. Taylor Barnes, and talked mostly about logistics. <br> We agreed to set a soft deadline internally for us to push to github our progress every wednesday night, or to send a message to the team's group chat explaining why there wasn't anything pushed/issues. <br> 
We also talked about breaking down the tasks that we have into even smaller tasks that would be assigned to one person each since that is what was recommended during the Capstone Project Class' synchronous lecture on Tuesday. <br>
We also discussed wether we should offer to send emails to the sponsors throughout the week with written updates, but decided not to unless asked, because we realized that we have been spending so much time every week managing the project (taking notes, submitting proposals, creating slides to present to Dr. Barnes and slides to present to the sponsors, etc..) that we end up not having to actually work on the project. <br>
For the rest of the meeting we talked about our schedules for the upcoming weeks since we had to move some our meetings around (sponsors are not available on Friday, and Yara will not be available on Monday). 

### Challenges we faced this week
- Technical difficulties in transitioning from jupyter notebooks to OOP (also time consuming).
- Model performance issues, particularly in atom type classification (CD, CC, and NC atom types mentioned above).
- Project management burden, balancing documentation, scheduling, and actual work.
- Learning GitHub best practices to improve collaboration. We are all not very experienced with using GitHub efficiently, and we are trying to learn its features as we go. 
- Limited time due to CS267 homework and work made it difficult for the team members to allocate the amount of attention we needed for the project this week.

### Our Next Steps
- Develop & Validate GNN Model:Implement a simple GCN/MPNN model.
- Compare featurization-based vs. embedding-based approaches.
- Data Analysis & Clustering: Scaffolding/Substructure Analysis. Explore similarity Metrics (Butina/Tanimoto).
- Automate Testing & CI: Implement automated tests via GitHub Actions.
- Retrain Model on GAFF2 Atom Types: Stick to GAFF2 for consistency.
- Implement multiple train/test splits for robust evaluation.
- Start maintain logs of all experiments for reproducibility.

# Week 6 Notes
General Updates
Continued progress on data pipeline implementation and modularization.
Implemented Random Forest (RF) featurization with and without relative distance features.
Started GNN implementation, experimenting with GAT and GCN architectures.
Developed a cross-validation module for dataset splitting (K-Fold vs. random vs. stratified).
Generated heatmaps for atom type confusion matrix results.
Set up PyG (PyTorch Geometric) for GNN development.
Integration of Espaloma embeddings into RF and GNN models in progress.
GitHub CI issues: Berkeley GitHub does not support GitHub Actions, forcing us to run tests locally.

### Meeting with Sponsors
 Date: Friday, February 21st, 2025
 Attendees: Dr. Reed Harrison, Dr. Rohith Mohan, Jeremy Millford, Brandon Robello, Yara Khoury
 Note Taker: Yara Khoury
 Presenter: Brandon Robello

Updates on Progress
New X Featurization and GAFF2 Atom Typing
7,535 molecules in ZINC → 6,327 molecules processed with Antechamber.
Achieved >80% accuracy in predicting 77 GAFF2 atom types out of 95 possible.
No deep analysis yet on molecules that failed processing.
Key Discussion Points
Testing Distance Features

Sponsors asked if we tested distance-based features, and we confirmed not yet.
Concern: If the model is not trained with a diverse distribution of conformers, performance may suffer.
Alternative approach: Ignore 3D space and focus only on molecular connectivity.
Challenge: RDKit does not have built-in functionality for this, so we would need to manually implement it.
Dr. Reed's Suggestion: Use NetworkX to construct a molecular network for analysis.
GNN Implementation

Planned to use PyTorch Geometric (PyG) from scratch.
Sponsors haven’t used PyG but are fine with us using it since we are familiar with it.
Espaloma Embeddings & DeepChem

Consider recreating a model using Espaloma embeddings.
Espaloma embeddings can work in both GNNs and standard deep learning models.
Recommended we explore DeepChem, as it might be helpful.
Project Management & GitHub Workflow

Sponsors don’t use GitHub internally, but they advised us to think efficiently about when to document changes.
We do not need to commit every small change—focus on meaningful updates.
Divide tasks further so each task is assigned to a single person instead of a group.
Gantt Chart & Scrum Notes for Transparency

Sponsors requested a Gantt chart in our presentations to track overall progress.
They also asked for our scrum notes so they can see who is working on what.
Dr. Reed mentioned he did not fully understand the accuracy metrics we were reporting, so we should improve clarity in future updates.

### Team Meeting Notes
 Date: Tuesday, February 25th, 2025
 Attendees: Yara Khoury, Brandon Robello, Jeremy Millford
 Note Taker: Yara Khoury

Progress on Data Pipeline Implementation
Step 1: Read molecules from SDF and MOL2 files →  Completed.
Step 2: Convert molecules into graph representations →  In progress.
Step 3: Extract atomic and molecular features → Brandon’s task (RDKit features still missing).
Step 4: Standardize/normalize data as requested by sponsors → Pending.
Step 5: Split data into train/test sets (scaffold-based) → Can use random splitting as a baseline.
Step 6: Implement a Dataloader to manage batches → Pending research on available tools.
Step 7: Use PyTorch’s DataLoader for batching → Planned.
Step 8: Optimize efficient molecular graph loading → Planned.
Additional Discussion Points
Cross-Validation Implementation

Jeremy suggested incorporating cross-validation for better model evaluation.
Brandon will work on integrating Espaloma embeddings into RF.
Need to test Jeremy’s feature extraction code (edge connections, etc.).
Dataset Completeness

Some atom types are underrepresented in the dataset.
Should we stick with the dataset provided or look for missing atom types elsewhere?
Possible sources:
ChemBL: Find molecules and download MOL2 files.
MolVS: Tool to check molecule validity.
Decided: MOL2 is lower priority, focus on getting SDF fully functional first.
Project Management & GitHub Issues

Updated project board and reviewed assigned tasks.
GitHub Berkeley does not support GitHub Actions, so we must run tests locally.
Created two new GitHub issues:
Implement Espaloma embeddings in RF.
Implement Espaloma embeddings in GNN.

### Meeting with Dr. Barnes (Mentor Meeting)
Date: Thursday, February 27th, 2025
Attendees: Dr. Taylor Barnes, Yara Khoury, Brandon Robello, Jeremy Millford
Note Taker: Jeremy Millford
Presenter: Jeremy Millford

Progress Updates
Brandon:
Implemented RF featurization with/without distance-based features.
Generated heatmap for atom type confusion matrix.
Researched graph representation techniques.
On-hold: PyTest, CI workflow.
Yara:
Implemented data pipeline scaffolding (dataset loading, featurization, data splitting, batching, training).
Developed cross-validation module.
On-hold: Integrating read_molecules.py and clean_molecules.py into the pipeline.
Jeremy:
Implemented first GNN model (GAT & GCN).
Set up PyG pipeline.
Started hyperparameter tuning.
On-going: Espaloma embedding integration into GNN.
Key Discussion Points
CI Workaround for Berkeley GitHub

Dr. Barnes agreed that if CI isn’t feasible, we should implement a manual verification process (e.g., checkboxes to confirm tests passed locally).
Heatmap Analysis & Model Refinement

Next Step: Improve feature representation by incorporating more neighborhood information.
If necessary: Implement penalty functions for misclassification.
Exploring Knowledge-Guided Graph Representations

Brandon read a paper on Molecular Mind Graph, which used molecular connections as input for better GNN performance.
Dr. Barnes suggested exploring custom model architectures for improved performance.
Expanding Dataset Scope

We might consider a larger dataset to include more diverse atom types.
Balance needed: Expanding too much may reduce accuracy in our specific domain.
Challenges We Faced This Week
Berkeley GitHub not supporting CI, forcing us to manually run tests.
Complexity in implementing molecular connectivity-based features without RDKit support.
Espaloma embedding installation issues—considering Docker for easier installation.
Unclear accuracy interpretation in sponsor meetings—need better metric explanation.
Striking a balance between dataset expansion and maintaining accuracy in our target domain.

Next Steps:
Finalize GNN implementation with optimized featurization.
Compare featurization-based vs. embedding-based approaches.
Continue cross-validation experiments.
Implement better tracking & visualization for project progress (Gantt chart, updated issues).
Test Espaloma embeddings integration into both RF and GNN models.

------------------------------------------------------------

# **Week 7**

### **Meeting with Sponsors**  
Date: Wednesday, February 26th, 2025  
Attendees: Dr. Reed Harrison, Dr. Rohith Mohan, Dr. Taylor Barnes, Jeremy Millford, Brandon Robello, Yara Khoury  
Note Taker: Yara Khoury  
Presenter: Jeremy Millford  

We started by updating the sponsors on our progress.  

Brandon:  
- Implemented RF featurization with and without relative distance neighborhood.  
- Generated heatmaps for atom type confusion matrix.  
- Researched graph representation methods.  
- On-hold: PyTest, CI Workflow.  

Yara:  
- Implemented data pipeline scaffolding, including dataset loading, featurization, data splitting, batching, and training.  
- Developed K-Fold cross-validation module.  
- On-hold: Integration of read_molecules.py and clean_molecules.py.  

Jeremy:  
- Implemented first GNN model (GAT & GCN).  
- Set up PyG pipeline.  
- Performed hyperparameter tuning (grid search, learning rate decay, early stopping).  
- On-going: Espaloma embedding integration into GNN.  

Key Discussion Points:  
- CI Expectations: Sponsors clarified that GitHub Actions is not required. A simple script to log past results is sufficient.  
- Espaloma Embedding Issues: If installation remains difficult, consider using Docker.  
- Evaluating the GNN Model:  
  - Dr. Reed suggested tracking loss function trends over epochs.  
  - Consider visualizing learning rate decay.  
  - Sponsors recommended comparing grid search vs. random search for hyperparameter tuning.  
- Dataset Bias & Molecule Batching:  
  - If all molecules in a batch share the same scaffold, the model may overfit.  
  - Introduce noise or shuffle data to prevent pattern biases.  
- Espaloma Featurization:  
  - Sponsors asked if Brandon and Jeremy were working on the same implementation—confirmed they were collaborating.  
  - Sponsors offered to generate embeddings for us if we don't have access.  
- Heatmap Results & Performance Analysis:  
  - With relative distance featurization: 81% accuracy on 75 GAFF2 atom types.  
  - Without neighborhood featurization: 50% accuracy (model overfits to common atom types).  
  - Sponsors emphasized the need to capture atomic connectivity.  
  - Suggested calculating two accuracy metrics:  
    1. How often the model correctly predicts the element (C, H, N, S, etc.).  
    2. How often it correctly predicts the specific atom type.  
- Exploring Knowledge-Guided Pretraining:  
  - Brandon found a paper on using molecular connectivity as a feature.  
  - Sponsors recommended implementing RF baseline with these new descriptors before modifying GNNs.  
  - Additional Feature Considerations:  
    - Incorporate ring size information (5, 6, 7-membered rings).  
    - Use molecular fingerprints & descriptors for pretraining.  
  - To-Do: Verify licensing of the referenced dataset and check if we can use the latent embeddings.  

---

### **Team Meeting**  
Date: Monday, February 24th, 2025  
Attendees: Yara Khoury, Brandon Robello, Jeremy Millford  
Note Taker: Yara Khoury  

Key Discussion Points:  
- GNN Progress & Evaluation:  
  - Brandon added embeddings for atom types and GAT layers.  
  - Accuracy score and F1 score implemented.  
  - Current results:  
    - GNN: 67% accuracy (better generalization, but worse specificity).  
    - Cross-category misclassification: ~5%.  
  - RF model was better for small sample sizes but lacked specificity.  
  - Next Step: Refine GNN to focus on atomic neighborhoods.  

- Exploring Message Passing Neural Networks (MPNN):  
  - Discussed implementing MPNN for atom type prediction.  
  - Outlined MPNN architecture and required features.  

- Task Assignments:  
  - Yara: Scaffolding work.  
  - Jeremy: Explore similarity scores.  
  - Brandon: Finalize GNN implementation, work on connectivity mapping and clustering.  
  - Jeremy & Brandon: Explore Espaloma embeddings.  
  - All: Track dataset performance and maintain testing logs.  

- GitHub & Project Management:  
  - Reviewed and closed completed GitHub issues.  
  - Updated roadmap; plan to take weekly screenshots of progress.  

---

### **Meeting with Dr. Barnes (Mentor Meeting)**  
Date: Thursday, February 27th, 2025  
Attendees: Dr. Taylor Barnes, Yara Khoury, Brandon Robello, Jeremy Millford  
Note Taker: Yara Khoury 
Presenter: Yara Khoury   

Key Discussion Points:  
- **Model Bias Toward Carbon**  
  - Dr. Barnes observed that many atoms are misidentified as carbon.  
  - Potential Cause: Dataset imbalance—carbon is the most frequent element.  
  - Potential Solutions:  
    - Train model on local atomic environments instead of whole molecules.  
    - Introduce penalty functions for overclassification of carbon.  
    - Implement two-step classification (element prediction → specific atom type prediction).  

- **Subgraph-Based Training**  
  - Instead of training on whole molecules, the model will now learn from local atomic environments.  
  - Data augmentation effect: Breaking molecules into subgraphs increases the dataset size to 1.8 million atomic environments.  

- **Heatmap & Clustering Analysis**  
  - Initial clustering (DBSCAN) had limited separation.  
  - UMAP visualizations showed some stratification.  
  - Next steps: Continue refining clustering approaches.  

- **Random Forest Model Storage Issue (Yara’s Issue)**  
  - Problem: RF model size exceeded 22GB.  
  - Troubleshooting Attempts:  
    - Found that training data was being stored in the model.  
    - Removing training data reduced size to 6GB, but still large.  
    - Next Step: Investigate nested objects inside the model.  

- **GitHub SSH Key Issue (Yara’s Issue)**  
  - Problem: SSH key for Berkeley GitHub does not persist after restarting the terminal.  
  - Dr. Barnes' Suggestions:  
    - Temporarily move regular GitHub credentials and test again.  
    - Add the SSH key loading command to `.bashrc` or `.profile`.  

---

### **Challenges We Faced This Week**
- Model bias toward carbon—defaulting to the most common atom type.  
- Large RF model size (22GB)—training data was being saved inside the model.  
- GitHub SSH issues—requiring manual SSH key entry every restart.  
- GNN struggles with specificity—better generalization but poor atom type prediction.  
- No CI support in Berkeley GitHub—tests must be run locally.  

---

### **Next Steps**
- Refine GNN model with subgraph-based learning.  
- Implement two-step classification (element type → specific atom type).  
- Optimize RF model storage & debug training data issue.  
- Finalize dataset stratification & cross-validation setup.  
- Enhance project tracking with better visualizations.  

------------------------------------------------------------------------------

# Week 8  

### Sponsors Meeting 
Date: Friday, March 7, 2025  <br> 
Attendees: Dr. Reed Harrison, Dr. Rohith Mohan, Jeremy Millford, Brandon Robello, Yara Khoury  <br> 
Note Taker: Yara Khoury  <br> 
Presenter: Yara Khoury <br> 

We started by updating the sponsors on our progress.  

Brandon:  
- Improved Jeremy’s GNN model by adding atom embeddings and a GAT (Graph Attention Network) layer.  
- Extended the sdf_dataset by adding 9 new atomic features.  
- Created a metrics script that produces heat maps and other exploratory data analysis (EDA) outputs.  
- On-going: Working on integrating Yara’s dataset work into his model.  
- Developed a trainer class for the GNN training pipeline.  
- Explored graph embeddings clustering and subgraph representation of atoms and their neighbors.  

Yara:  
- Pushed the initial data pipeline (K-fold splits, training, batching).  
- Implemented parts of Brandon’s metrics script into the pipeline’s evaluation step.  
- Fixed previous logging issues.  
- On-going:  
    - Troubleshooting size issues with the Random Forest model.  
    - Met with Dr. Barnes for guidance on troubleshooting pipeline issues.  

Jeremy:  
- Worked on the initial GNN model.  
- Established milestone, due dates, and project planning roadmap.  
- On-going:  
    - GNN validation and architecture improvements.  
    - Planning next steps for model training and evaluation.  

---

Model Performance and Training  
- **Baseline GNN Model:**  
    - 2 GCN layers with a 64-node hidden layer using ReLU activation.  
    - Batch size: 32, Learning rate: 0.001, Epochs: 20.  
    - 80/20 train-test split.  
    - Achieved 65% accuracy.  

- **GNN with Atom Type Embeddings (GNN_em):**  
    - Same architecture as baseline, but with an added embedding layer for atom types.  
    - 75 atom types embedded into a 16-dimensional space.  
    - Adam optimizer and cross-entropy loss.  
    - Achieved 87% accuracy.  

- **GNN with Graph Attention Networks (GNN_GATem):**  
    - Same as GNN_em, but replaced GCN layers with GAT layers.  
    - Used 4 attention heads.  
    - Achieved 89.7% accuracy.  
    - Better alignment with reference atom types, but cross-category misclassification remains.  

---

Key Discussion Points  
- **Model Struggles with Small Sample Specificity:**  
    - The model focuses too much on the global molecular structure rather than atomic-level features.  
    - Needs more localized learning, capturing first and second-degree atomic neighbors.  
    - Explore Message Passing Neural Networks (MPNN) for better atom-level representations.  

- **Cross-Category Misclassification:**  
    - Misclassification is higher for less prevalent atom types (e.g., heavy atoms).  
    - A large portion (5%) of the 10% misclassification is due to cross-category errors (e.g., hydrogen predicted as carbon).  
    - Solutions discussed:  
        - Train the model on local atomic environments instead of the whole molecule.  
        - Introduce penalty functions for overclassification of certain atom types (e.g., carbon).  
        - Implement a two-step classification:  
            - First step → Predict the element.  
            - Second step → Predict the specific atom type.  
        - Use subgraph-based training:  
            - Break down molecules into subgraphs of atomic neighborhoods to improve local learning.  
            - Training on subgraphs increased dataset size from 7,000 molecules to over 180,000 atom environments.  
            - Potential over-representation of common atoms (e.g., carbon) may require filtering.  
            - Assign weights to atom types based on their prevalence.  

- **Embedding Representation and Clustering:**  
    - Brandon showed visualization of embeddings using t-SNE and UMAP.  
    - Baseline model showed limited clustering, while the GNN with embeddings showed improved clustering.  
    - DBSCAN clustering did not reveal strong grouping, indicating room for improvement in feature representation.  

- **Standardization and Normalization:**  
    - No standardization or normalization applied since embeddings are one-hot encoded.  
    - Suggested testing whether normalization improves performance.  

- **Validation and Training Strategy:**  
    - Recommended adding a train-validation-test split to track performance better.  
    - Monitor both training and validation loss curves to prevent overfitting.  
    - Suggested using early stopping when validation loss starts increasing.  
    - Ensure the same train-test splits are used across models for consistency.  

- **Architectural Adjustments:**  
    - Discussed trying deeper GNN architectures and ensemble models.  
    - Suggested reviewing Espaloma’s training scheme for reference.  
    - Cross-entropy loss is currently being used, which aligns with Espaloma's approach.  
    - Testing different loss functions and increasing training epochs might improve performance.  

---

Exploratory Clustering and Subgraph Training  
- Training on subgraphs could improve performance on less prevalent atom types.  
- Extracting subgraphs increased dataset size from 7,000 molecules to over 180,000 atom environments.  
- Concern about over-representing certain atoms (like carbon) due to repeated subgraphs.  
- Solutions discussed:  
    - Filter out duplicate subgraphs.  
    - Assign weights to atom types based on their prevalence.  
    - Add ring size as a feature to improve accuracy for cyclic structures.  
    - Include edge properties (e.g., single vs. double bonds) in the model.  

---

Future Model Improvements  
- Train using both global and local information (ensemble approach).  
- Adjust learning rate and training epochs for better convergence.  
- Implement cross-validation and monitor training vs. validation loss curves.  
- Add ring size and other molecular properties as features.  
- Introduce penalty functions and re-balance the dataset based on prevalence.  
- Improve embedding space clustering by refining feature extraction.  

---

Project Management and Planning  
- Jeremy created a Gantt chart to track milestones and task completion.  
- Milestones include:  
    - Model implementation.  
    - Validation phase.  
    - Model performance evaluation.  
    - Final report and GitHub documentation.  
- Using GitHub Milestones to track deliverables and progress toward final goals.  
- Plan to integrate feedback from Espaloma and other models to refine architecture.  

---

Next Steps  
- Continue refining GNN model, focusing on atomic-level learning.  
- Implement subgraph-based training and penalty functions.  
- Add train-validation-test split and track validation loss.  
- Improve misclassification handling by assigning weights to less frequent atom types.  
- Increase training epochs and monitor loss curves for overfitting.  
- Finalize metrics and evaluation script for better model comparison.  
 

### Team Meeting  
Date: Monday, March 10, 2025  
Attendees: Yara Khoury, Brandon Robello, Jeremy Millford  
Note Taker: Yara Khoury  

We started by reviewing the progress made over the past week and discussing technical updates and next steps.  

General Updates:  
- Yara pushed the initial data pipeline (K-fold splits, training, batching) and reviewed it with the team.  
- Jeremy worked on refining the initial GNN model and explored message-passing mechanisms.  
- Brandon improved Jeremy’s GNN model by adding atom embeddings and a GAT (Graph Attention Network) layer.  
- Brandon extended the sdf_dataset by adding 9 new atomic features and shared a metrics script for exploratory data analysis (EDA).  

- On-going:  
    - Brandon plans to integrate Yara’s dataset work into his model, since it seems more robust than what he had.  
    - Yara fixed previous logging issues and addressed data pipeline consistency issues.  

---

Embedding Issues and Data Leakage  
- Brandon initially misunderstood how embeddings worked.  
    - Thought the embeddings were separate spaces for training and visualization.  
    - Attempted to embed atom type labels directly into the model, which caused data leakage.  
    - Resulted in artificially high accuracy (~91%) due to the model learning from the embedded labels rather than the molecular structure.  
- Bad news but also good new since we caught this early on and we were able to work around it. 

- Lessons learned:  
    - Graph embeddings are more effective than one-hot encoding for categorical features.  
    - Future models may benefit from embedding categorical features instead of one-hot encoding.  

---

Message Passing Neural Networks (MPNN)  
- Jeremy began working on the message-passing mechanism for PyTorch Geometric.  
- Goal is to use MPNN to pass information between nodes (atoms) based on atomic neighbors.  

Discussed Building an Ensemble Model:  
- Pipe in atomic number directly into the model since it is known for each atom.  
- Allow the model to make an initial decision on which sub-model to use.  
- Train separate sub-models for different atom types (e.g., carbon, sulfur, nitrogen).  
- Goal is to handle highly prevalent atom types (e.g., carbon) differently from rarer ones (e.g., sulfur).  
- Key benefit: Reduce misclassification by improving the model’s ability to differentiate atom types based on context.  

---

Multi-Model Approach and Stratification  
- Discussed creating a hierarchical classification system:  
    - Step 1 → Predict the element.  
    - Step 2 → Predict the specific atom type.  
- Model would use stratified training for different elements (e.g., carbon, sulfur) based on unique feature distributions.  
- Goal is to improve specificity and reduce cross-category misclassification.  

---

Functional Group Recognition and Context  
- Discussed improving message-passing mechanism by adding functional group context.  
    - Example: Sulfur atoms in thiols and thioethers have different chemical environments.  
    - Message passing could account for these contextual differences to improve accuracy.  
    - Example: Hydrogen atoms may only care about neighboring electron-withdrawing groups (like oxygen), not functional groups.  
- Goal is to adapt message-passing based on atomic context.  

---

Cross-Category Misclassification  
- Misclassification occurs more frequently for rare atom types (e.g., sulfur, nitrogen).  
- Goal is to improve classification precision without losing generalization.  
- Suggested solutions:  
    - Assign weights to rare atom types to increase their influence on the model.  
    - Introduce penalty functions for overclassification of prevalent atom types. This was recommended to us by Dr. Barnes in our meeting with him last week.   

---

Model Convergence and Early Stopping  
- Current model does not use early stopping.  
- Suggested implementing early stopping based on validation loss to prevent overfitting.  
- As Dr. Mohan recommended monitoring training vs. validation loss to determine when to stop.  
- Potential for increasing epochs since training has not plateaued yet.  

---

Feature Representation and Ring Size Encoding  
- Brandon implemented a feature to encode ring size into the model.  
    - Used RDKit to extract ring size information and one-hot encode it.  
    - Resulted in a **5-6% accuracy increase**.  
- Suggested adding other structural features (e.g., bond type, aromaticity) into the feature vector.  
- Potential to add molecular fingerprints for further improvement.  

---

Espaloma and NAGL (Neighbor-Aware Graph Learning) Architecture  
- We explored Espaloma and NAGL model architectures for insights into improving the GNN design.  
- Espaloma’s code is difficult to follow; NAGL is more accessible.  
- We decided to go to our mentor for help here. 
    - Ask Dr. Barnes to review both architectures for recommendations.    

---

GitHub Issues and Task Assignment  
- Team discussed better handling of GitHub issues:  
    - Assign owners to all issues to improve tracking.  
    - Use GitHub milestones to connect issues with project goals.  

---
    
Training Adjustments and Next Steps: 
- Increase training epochs and monitor for overfitting.  
- Improve message-passing mechanism to adapt based on atom type.  
- Test multi-model approach and ensemble training.  
- Finalize ring size encoding and explore other feature additions (e.g., aromaticity, chirality).  
- Set up early stopping and track training/validation loss curves.  
- Finalize and push updated pipeline to GitHub.   
- Continue refining GNN model using subgraph-based training.  
- Implement functional group-based message-passing.  
- Improve error handling and pipeline efficiency.  
- Incorporate additional structural features into the GNN model.  
- Push updates to GitHub and prepare for next round of validation.  
 

### Mentor Meeting 
Date: Thursday, March 13th, 2025  
Attendees: Dr. Taylor Barnes, Yara Khoury, Brandon Robello, Jeremy Millford  
Note Taker: Yara Khoury
Presenter: Brandon Robello   

We started by reviewing the progress made over the past week and discussing technical updates and next steps. Dr. Barnes provided feedback on accuracy issues, model architecture, and training strategies.  

---

General Updates:  
- We informed Dr. Barnes of the misunderstanding we had of embeddings and of the data leak it has caused. 
- Brandon removed the data leak caused by the atom embeddings layer, which led to a 16% drop in accuracy (from 89% to 73%).  
- After implementing ring member featurization and increasing hidden layer size, accuracy improved to **82%**.  
- Yara fixed the GitHub permission issue she was facing last week.  
- Yara fixed a large Random Forest classifier saving issue.  
    - In Brandon's RF Classifier, the training method was saving all the training data as it goes. 
    - This was due to the `oob_score` flag in scikit-learn being set to `True`. This tells the Random Forest to use "out-of-bag" samples to estimate the model's accuracy during training. Out-of-bag samples are data points that weren't used to train certain trees in the forest (since Random Forest uses bootstrap sampling). To calculate this score, the model needs to remember which samples were used to train which trees, effectively storing information about the training data  

---

Subgraph-Based Training  
- Brandon implemented subgraph extraction using PyG’s built-in methods (instead of coding from scratch).  
- Subgraphs were created for each central atom and its neighboring atoms.  
- The subgraphs were added to the GNN dataset to enable direct training on atomic environments.  
- Initial training on subgraphs improved accuracy by **3-4%** compared to full-graph training.  
- Dr. Barnes suggested exploring the impact of subgraph size and connectivity on misclassification.  

---

Accuracy Loss and Model Adjustments  
- Accuracy dropped from 89% to 73% after removing the data leak.  
- Improvements after removing the data leak:  
    - Increased hidden layer size from **64** to **512** nodes.  
    - Implemented ring member featurization using RDKit, improving accuracy by **5-10%**.  
    - Current accuracy is at **82%** with these changes.  
- Dr. Barnes recommended analyzing misclassified samples to identify patterns:  
    - Suggested printing out the 40 misclassified samples to identify common patterns.  
    - Highlighted the importance of understanding misclassification trends for rare atom types (e.g., sulfur).  

---

Cross-Category Misclassification  
- Misclassification rate reduced to 5% after changes.  
- Reduced cross-category misclassification (e.g., hydrogen misclassified as carbon).  
- Remaining misclassifications primarily involve rare atom types.  
- Dr. Barnes suggested introducing atomic number-based stratification to reduce ambiguity.  
- Suggested assigning weights based on atom type prevalence to reduce rare atom misclassification.  

---

Message Passing Neural Networks (MPNN)  
- Jeremy made progress on MPNN implementation:  
    - Set up a message update and forwarding mechanism.  
    - Working on defining how messages are passed between neighboring nodes.  
- Discussed ensemble approach for MPNN-based training:  
    - Use atomic number to direct atoms into specialized sub-models.  
    - Example: Train separate models for carbon, sulfur, nitrogen.  
    - Goal: Reduce cross-category misclassification and improve model specificity.  
- Dr. Barnes supported the idea of atom-specific base models:  
    - Suggested that smaller specialized models could be more efficient and accurate.  
    - Encouraged testing ensemble models for improved generalization.  

---

Feature Representation and Ring Size Encoding  
- We discussed the implementation of ring size encoding using RDKit.  
    - Identifies smallest ring size for each atom.  
    - Encodes the ring size as an additional feature.  
    - Resulted in **5-10% accuracy improvement**.  
- Dr. Barnes suggested further analysis of ring topology:  
    - Suggested checking misclassification rates for ringed vs. non-ringed structures.  
    - Encouraged adding other local topology features (e.g., aromaticity).  

---

Hyperparameter Tuning and Training Strategy  
- Brandon increased hidden layer size from **64** to **512** nodes.  
    - Resulted in improved context learning.  
- Increased model depth from **2 layers** to **4 layers**:  
    - No significant accuracy improvement from adding more layers.  
    - Dr. Barnes suggested that overfitting might be an issue.  
- Dr. Barnes suggested adding dropout and regularization to prevent overfitting.  
- Recommended focusing on base models and featurization before extensive hyperparameter tuning.  

---

Ensemble Models and Specialized Training  
- Discussed creating an ensemble model combining GNN and MPNN models:  
    - Example: AlphaFold is an ensemble model of four different architectures.  
    - Could improve generalization and reduce misclassification.  
    - Train separate models for specific atom types (e.g., carbon, nitrogen, sulfur).  
    - Allow the model to make initial decisions based on atomic number.  
- Dr. Barnes supported the idea of ensemble models for atom typing:  
    - Suggested that smaller specialized models could reduce computational overhead.  
    - Encouraged training on context-specific environments (e.g., ringed carbons vs. terminal carbons).  

---

Misclassification Analysis and Error Patterns  
- Dr. Barnes recommended analyzing misclassification patterns based on local environment:  
    - Example: How often are carbons misclassified depending on their neighboring atoms?  
    - Suggested examining connectivity patterns (e.g., ringed vs. non-ringed).  
- Encouraged analyzing whether the model performs better for specific functional groups or atom types.  
- Suggested grouping misclassifications based on similarity in connectivity.  
- Dr. Barnes suggested using early stopping based on validation loss to prevent overfitting.  
    - Recommended plotting training vs. validation loss curves.  

---

Model Interpretability and Ambiguity  
- Dr. Barnes emphasized the importance of interpretability:  
    - Sponsors may care more about model interpretability than accuracy alone.  
    - Suggested asking sponsors about ambiguous atom types and critical classifications.  
    - Example: Which atom types require higher accuracy due to ambiguity in human classification?  
- Suggested adding annotations to the heatmap to reflect ambiguous classifications.  
    - Could use color coding to highlight high-ambiguity classifications.  
- Encouraged improving interpretability by adding explanations for why certain atom types are misclassified.  
- Dr. Barnes also suggested incorporating a utility function to weight different misclassifications differently, based on their criticality.

---

Espaloma and NAGL Architecture:  
- Brandon explored Espaloma and NAGL models for insights into improving the GNN design.  
    - Espaloma code is difficult to follow; NAGL is more accessible.  
    - Suggested asking Dr. Barnes for guidance on interpreting Espaloma’s architecture.  
- Dr. Barnes encouraged comparing Espaloma’s reported accuracy with real-world performance.  
    - Espaloma reported ~99% accuracy, but sponsors observed misclassification in critical cases.  

---

GitHub and Project Planning:   
- Jeremy created a Gantt chart to track milestones and task completion.  
- Milestones include:  
    - Model implementation.  
    - Validation phase.  
    - Model performance evaluation.  
    - Final report and GitHub documentation.  
- Planning to use GitHub milestones to connect issues with project goals.  

# Week 9  

### General Updates for the Week

This week was a little hectic for our team. We made little progress, mostly done by Jeremy. We could meet on Monday nor Wednesday, as Brandon faced some scheduling issues on Monday and Yara was hospitalized on Wednesday. All three team members were also a little occupied by the CS267 homework that we have due on Friday. The updates we have are listed in the mentor meeting below. 

### Mentor Meeting
Date: Thursday, March 20st, 2025  
Attendees: Dr. Taylor Barnes, Yara Khoury, Brandon Robello, Jeremy Millford  
Note Taker: Yara Khoury  
Presenter: Jeremy Millford

We started by reviewing the progress made over the past week and discussing technical updates and next steps. Dr. Barnes provided feedback on accuracy issues, model architecture, and training strategies.  

---

General Updates:   
- No major progress due to scheduling conflicts.  
- On-going:  
    - Researching ensemble atom-specific base models for hydrogen, carbon, nitrogen, oxygen, and sulfur.  
    - Exploring graph embeddings clustering and subgraph representation.  
    - Investigating cross-category misclassification issues.  
    - Jeremy developed a data logging function in the trainer class.  
    - Built and tested the initial MPNN class.  
    - Started exploring ensemble methods for atom typing.  
    - Conducted CUDA testing for model optimization.  
    
---

Espaloma Test Results and Mismatch Analysis  
- Jeremy reproduced the Espaloma atom typing recovery experiment using the documentation.  
    - Accuracy seemed high (~98-99%).  
    - Identified 37 mismatched pairs.  
        - Only one mismatch involved different elements.  
        - Example: Molecule **ZINC05369575** – legacy type **p3** was mismatched with nn type **sx**.  
    - Most mismatches involved subtle intra-category errors rather than major element misclassifications.  
- Dr. Barnes shared that the progress we have made so far is good and emphasized that resolving intra-category misclassifications will have a greater impact at this stage.  

---

Ring Membership and Featurization  
- Current ring membership featurization tracks:  
    - Number of rings each atom is part of.  
    - Size of the rings.  
    - One-hot encoding for ring membership.  
- Dr. Barnes suggested improving featurization by capturing:  
    - Whether the atom is attached to a ring (not just a member).  
    - Include edge properties to capture if bonds are part of a ring.  
    - Example: An atom attached to two six-membered aromatic rings should be represented differently than one within a single ring.  
    - Solution: Add this information to the bond embeddings to distinguish between attachment and membership.  

---

Cross-Category vs. Intra-Category Misclassification  
- Significant improvement in cross-category misclassification with MPNN:  
    - Only one cross-category mismatch across the entire test set.  
    - Model confusion matrix shows more clustering by element.  
- Remaining challenge:  
    - High misclassification rate within certain atom types (e.g., CQ, CP, CA).  
    - CP and CQ are both SP2 carbons connected to two rings, but represented as different types in the dataset.  
    - Suggested solution:  
        - Improve ring featurization to account for connectivity within multi-ring systems.  
        - Add context for neighboring ring structures.  

---

Model Interpretability and Ambiguity  
- Dr. Barnes suggested examining Espaloma and OpenFF’s feature sets to confirm coverage:  
    - Current features include:  
        - Element type (one-hot encoded)  
        - Bond degree  
        - Aromaticity  
        - Hybridization  
        - Ring size and membership  
    - Missing features:  
        - Average formal charge (average over all resonance forms).  
        - Bond information about attachment to rings.  
    - If misclassification is happening where multiple resonance structures exist, adding average formal charge could resolve ambiguity.  
- Recommended classifying ambiguous misclassifications:  
    - Example: CP and CQ both represent SP2 carbons connected to two rings — improving connectivity encoding could resolve this.  

---

Resolving CQ, CP, and CA Misclassification  
- CP and CQ are almost always misclassified as CA.  
    - CA represents SP2 carbon in an aromatic system.  
    - CP and CQ are SP2 carbons in biphenyl systems (connected to two rings).  
- Suggested solution:  
    - Improve feature encoding for neighboring rings.  
    - Capture differences in ring attachment vs. membership.  
    - Use bond embeddings to encode attachment status.  

---

Bond Information and Edge Properties  
- Current bond embeddings include:  
    - Bond type (single, double, aromatic).  
    - Aromaticity information.  
- Missing information:  
    - Whether the bond is attached to a ring.  
    - Whether the bond is part of multiple rings.  
- Dr. Barnes suggested modifying bond embeddings to capture this context.  
    - Example: A bond attached to two rings should carry distinct information compared to a bond within a single ring.  

---

MPNN and Ensemble Strategy  
- Current MPNN implementation shows promise:  
    - Improved clustering in the confusion matrix.  
    - Reduced cross-category misclassification.  
    - Better alignment with elemental classes.  
- We discussed with Dr. Barnes the idea of atom-specific base models:  
    - Training smaller models for hydrogen, carbon, nitrogen, oxygen, and sulfur.  
    - Training on smaller datasets could reduce computation time and improve accuracy.  
- Suggested testing MPNN within an ensemble framework:  
    - First step → Predict element type.  
    - Second step → Direct to element-specific sub-model for final classification.  

---

Feature Contribution and Removal Testing  
- Dr. Barnes suggested testing feature importance by removal:  
      - Example: Test how accuracy changes when ring membership is removed.  
      - Goal: Identify which features contribute most to accuracy.  
    - Suggested visualizing differences in heatmaps when specific features are removed.  
    - Suggested creating heatmaps that display both absolute misclassification counts and percentages.  
      - Example: Does a 5% misclassification rate represent 3 atoms or 300?  

---

Feedback on Project Direction  
- Dr. Barnes encouraged focusing on resolving intra-category misclassification first.  
- Suggested focusing on:  
    - Improving ring membership and attachment encoding.  
    - Exploring ensemble models for atom-specific training.  
    - Testing feature removal to determine contribution.  
    - Analyzing misclassified samples to identify patterns.  
- Dr. Barnes emphasized that improving intra-category accuracy will likely yield greater improvements than further reducing cross-category errors.  

---

Next Steps  
- Improve ring feature encoding to distinguish attachment vs. membership.  
- Modify bond embeddings to capture ring attachment status.  
- Test average formal charge feature to resolve resonance structure ambiguity.  
- Continue refining MPNN implementation and test within ensemble models.  
- Print and analyze misclassified samples to identify patterns.  
- Create heatmaps with absolute misclassification counts and percentages.  
- Continue comparing features with OpenFF and Espaloma.  
- Test feature importance by removal and analyze changes in accuracy.  
 

### Sponsors meeting
**Date:** Friday, March 14th, 2025  
**Attendees:** Dr. Reed Harrison, Dr. Rohith Mohan, Jeremy Millford, Brandon Robello, Yara Khoury  
**Note Taker:** Yara Khoury  
**Presenter:** Brandon Robello  

General Updates:
- Resolved a data leak caused by atom-type embeddings, which had previously boosted performance artificially.  
- After removing the data leak, accuracy dropped from **90% to 76%** but recovered to **82%** after adding ring feature encoding and adjusting hidden layer sizes.  
- Implemented new subgraph extraction using PyTorch Geometric methods to handle molecule graph and neighborhood subgraphs, improving accuracy from **76% to 80%** for baseline models.  
- Working on developing ensemble models by training smaller, atom-specific models based on atomic number to improve accuracy and specialization.  

---

Key Discussion Points:
- **Confusion Matrix Patterns:**  
    - CP and CQ are consistently misclassified as CA due to similarities in ring connectivity.  
    - Sponsors suggested treating CP and CQ as equivalent in post-processing to reduce error rates artificially.  
    - The model needs more detailed ring-based featurization to distinguish between single and multiple ring memberships.  
    - Similar misclassifications between hydrogen atoms (HX → H1) and nitrogen atoms (NX → NY) may be due to incomplete hydrogen assignment during training.  

- **Addressing Ambiguous Atom Types:**  
    - Sponsors noted that misclassifications between similar atom types (like SX and S6) are less critical unless they are chemically distinct.  
    - Suggested introducing more neighborhood-based features and expanding subgraph-based featurization to address this.  

- **Ring Membership and Neighboring Rings:**  
    - Model currently captures direct ring membership but not neighboring ring context.  
    - Dr. Mohan suggested encoding additional ring context in the bond information.  
    - Proposals to modify featureization to include ring size and neighboring ring connectivity.  

- **Potential Solutions for Difficult Classifications:**  
    - Introduce ensemble methods where initial classification assigns an atomic number, and a specialized model handles subtypes.  
    - Use rule-based post-processing for ambiguous atom types like CP and CQ.  
    - Improve interpretability by analyzing failure cases and understanding why certain atom types are consistently misclassified.  

- **Future Steps:**  
    - Test whether adding formal charge information or resonance structure data improves classification accuracy.  
    - Explore feature importance to identify which features contribute most to accurate predictions.  
    - Clarify which atom types are consistently misclassified and evaluate their importance for future model adjustments.  

# Week 10: Spring Break 

# Week 11 Notes
### Meeting with Sponsors  
Date: Friday, March 21st, 2025  
Attendees: Dr. Reed Harrison, Dr. Rohith Mohan, Jeremy Millford, Brandon Robello, Yara Khoury  
Note Taker: Yara Khoury  
Presenter: Jeremy Millford  

We started by presenting the progress made over the past week, including the latest results from the MPNN model, confusion matrix analysis, and plans for improving featurization and resolving misclassification issues.  

---

General Updates:  
    - Jeremy updated the confusion matrix from the MPN model. 
    - Overall model accuracy is in line with Espaloma’s reported performance (~98–99%).  
    - Reduced cross-category misclassification to one error across the full test set.  
    - On-going:  
        - Improving ring-based featurization.  
        - Exploring ensemble methods to resolve intra-category misclassification.  
 
    - Brandon Suggested refining subgraph extraction to include neighboring ring information.  
    - Working on improving context recognition for bifunctional systems (e.g., biphenyl systems).  
    - Exploring modifications to bond embeddings to capture ring attachment vs. membership.  
    - Proposed treating CP and CQ as equivalent atom types in post-processing.  

---

MPNN Model Performance and Misclassification Patterns  
- Current MPNN performance shows clear clustering by element.  
- Only **one cross-category misclassification** over the entire test set.  
- Remaining misclassification issues involve subtle intra-category errors:  
    - **CP and CQ** are consistently misclassified as **CA**.  
        - CP and CQ are SP2 carbons connected to two rings.  
        - CA is an SP2 carbon in a single aromatic ring.  
        - The model treats CP and CQ as interchangeable due to similar features.  
    - **H1 vs. Hx** misclassification:  
        - H1 is a hydrogen bound to an aliphatic carbon with an electron-withdrawing group.  
        - Hx is more ambiguous and may involve missing contextual information about neighboring functional groups.  

---

Ring Membership and Connectivity  
- Current ring membership featurization tracks:  
    - Number of rings an atom belongs to.  
    - Size of the rings.  
    - One-hot encoding for ring membership.  
- **Missing context:**  
    - Whether the atom is attached to a ring (not just a member).  
    - Bond information about whether it connects two rings or is part of multiple rings.  
- **Suggested Solution:**  
    - Modify bond embeddings to capture ring attachment status.  
    - Example: A bond connecting two aromatic rings should have distinct information from a bond within a single ring.  

---

CP and CQ Misclassification  
- CP and CQ are both SP2 carbons connected to two rings.  
- Espaloma lab assigns CP and CQ as distinct types despite their similarity.  
- **Dr. Mohan's Advice:**  
    - In post-processing, treat CP and CQ as equivalent to avoid inflating error rates.  
    - Implement a sequential manual typing correction:  
        - First encounter → Assign as CP.  
        - Second encounter → Assign as CQ.  
    - Reduce artificial misclassification due to overlapping definitions.  

---

H1 vs. Hx Misclassification  
- Model frequently misclassifies Hx as H1.  
- Potential cause:  
    - Hx may involve electron-withdrawing groups that are not well-captured by current featurization.  
    - Suggested adding context on nearby functional groups (e.g., oxygen, nitrogen).  
    - Example: An Hx attached to a hydroxyl or carbonyl group should carry distinct featurization.  
- **Dr. Mohan's Advice:**  
    - Add more electron density-based features.  
    - Improve bond feature encoding for functional group interactions.  

---

NX vs. NY Misclassification  
- NX and NY are nitrogen types that differ in hydrogen bonding patterns.  
- Misclassification may result from missing hydrogen assignment in the training set.  
- **Suggested Solution:**  
    - Improve consistency in training set hydrogen bonding data.  
    - Perform post-processing to correct nitrogen misclassification if consistent patterns emerge.  

---

Sulfur Misclassification (S6 vs. SX)  
- S6 and SX misclassification patterns identified in the sulfur confusion matrix.  
- SX is S6 in a specific functional group context.  
- **Dr. Mohan's Advice:**  
    - Accept some level of misclassification due to context dependency.  
    - Example: S6 and SX may have near-identical feature sets depending on the functional environment.  
    - Focus on improving functional group recognition rather than strict classification.  

---

Improving Context with Neighbor Information  
- Current subgraph extraction focuses on direct ring membership.  
- **Dr. Mohan's Advice:**  
    - Expand subgraph extraction to include neighboring rings and functional groups.  
    - Example: CP and CQ differentiation depends on connectivity to neighboring rings.  
    - Extend feature representation to second and third neighboring atoms.  
    - Capture conjugation and resonance effects across multiple rings.  
- **Dr. Harrison's Advice:**  
    - If model struggles to distinguish CP and CQ even after improving featurization, apply rule-based correction.  
    - Example: Assign CP or CQ based on neighboring ring count or conjugation state.  

---

Post-Processing Strategy for CP and CQ  
- Dr. Mohan recommended a manual correction pipeline:  
    - If the model misclassifies CP and CQ, manually assign them post-classification.  
    - Example: First CP → Assign as CP; second → Assign as CQ.  
    - Reduce artificial error inflation from similar atom types.  
- **Goal:**  
    - Improve classification accuracy without requiring major model retraining.  

---

Feature Importance and Contribution  
- Dr. Harrison suggested analyzing feature importance by removal:  
    - Remove specific features (e.g., ring membership) and measure accuracy change.  
    - Example: Removing ring size feature should reduce accuracy if it is a key factor.  
    - Goal: Identify which features contribute most to classification accuracy.  
- **Potential New Features:**  
    - Electron density and resonance structure information.  
    - Average formal charge across resonance forms.  
    - Improved ring connectivity encoding.  

---

Misclassification Tracking and Heatmap Improvements  
- Suggested adding absolute counts to the confusion matrix heatmap:  
    - Example: A 5% misclassification rate could represent 3 or 300 misclassified atoms.  
    - Goal: Improve interpretability and prioritization of misclassified cases.  
- Recommended tracking recurring misclassifications:  
    - Focus on fixing consistent patterns (e.g., CP/CQ, Hx/H1, S6/SX).  

---

OpenFF and Espaloma Feature Set Comparison  
- Current feature set includes:  
    - Element type (one-hot encoded).  
    - Bond type and degree.  
    - Aromaticity.  
    - Ring membership and size.  
- **Missing features:**  
    - Average formal charge over resonance forms.  
    - Functional group-based ring attachment status.  
- **Goal:**  
    - Match OpenFF and Espaloma feature set for consistency.  
    - Ensure model is not missing key features that could resolve ambiguity.  

---

Feedback on Project Direction  
- Dr. Mohan emphasized that resolving intra-category misclassification is the priority.  
    - Cross-category misclassification is already very low.  
- Focus on improving ring-based feature encoding and connectivity.  
- Suggested focusing on ensemble models and specialized training sets.  
- **Dr. Harrison's Advice:**  
    - If misclassification persists despite featurization improvements, explore rule-based corrections.  

### Team meeting 
Date: Monday March 31st 2025 <br/>
Attendees: Yara Khoury, Jeremy Millford, Brandon Robello <br/>
Note taker: Yara Khoury <br/>
Context: Spring Break Updates <br/>

1. The team reviewed the latest model performance for the custom Directed Message Passing Neural Network (D-MPNN).  
2. D-MPNN integrates:
   - Directed edge message passing  
   - Learned embeddings of atom i and j with bond features  
   - Attention mechanism for message aggregation  
3. The model achieved 99.5% accuracy, our highest to date.  
4. The team examined updated confusion matrices and error heatmaps for intra- and inter-category performance, focusing on remaining misclassifications, particularly among certain carbon and hydrogen atom types.  
5. Yara began drafting the final project report over spring break in anticipation of upcoming deadlines.  
7. Next steps include refining the evaluation library (metrics, visualization), performing ablation studies on ring/bridgehead features and attention weights, and completing code clean-up and documentation.  
8. All members reaffirmed tasks and project roles. The team is on track with the project roadmap and aims to finalize major components in the coming week.


### Mentor meeting
Date: March 28, 2025 <br/>
Attendees: Dr. Barnes, Brandon,and Yara. Jeremy was absent due to a family emergency. <br/>
Presenter: Yara Khoury <br/>
Note taker: Yara Khoury <br/>
Context: Discussion on D-MPNN model, penalty functions, attention implementation, and whether hierarchical classification is needed.<br/>

Performance Update: D-MPNN
Brandon presented the latest Custom D-MPNN results, which reached 99.5% accuracy on the test set.

The model integrates:
- Directed edges
- Learned embeddings for central atom (i), neighbor atom (j), and bond features
- A message-passing mechanism with learned attention weights

Dr. Barnes noted that no existing baselines use attention in this way and suggested that if this feature is indeed impactful on our model's accuracy, it could be publishable.

Attention Module & Interpretability. <br/>
- Each message is a transformed combination of atom i, atom j, and bond features, passed through a small MLP and a sigmoid to compute attention weights.
- The implementation was experimental and not yet analyzed thoroughly.

Dr. Barnes encouraged quantifying the effect of attention and interpreting the learned scores to understand their contribution to performance.

Misclassification Analysis.
- Key misclassifications involved CP and CQ atom types (bridgehead SP2 carbons in diphenyl systems) being predicted as CA (purely aromatic SP2).
- A new isBridgehead feature was added, which improved accuracy for these cases.
- Hydrogens (H1–H5) attached to electron-withdrawing groups (EWG) were often misclassified.
- A simple EWG encoding was introduced but may need refinement using SMARTS patterns or better featurization.

Dr. Barnes recommended analyzing the ambiguity of these atom types and suggested asking the sponsors which errors are "offensive" vs. those that are intrinsically ambiguous.

Penalty Functions & Structural Consistency
Yara is researching penalty functions, and suggested we implement the following:
- Invalid Configuration Penalty (e.g., N with 5 bonds)
- Edge Compatibility Penalty (e.g., EWG-EWG bonding)
- Ring Consistency Penalty
- Ensemble Disagreement Penalty

Dr. Barnes found these promising and emphasized that capturing the physical chemistry context—like bridgehead atoms or resonance environments—could solve many of the remaining misclassifications.

Hierarchical Classification: The team discussed the suggestion from the sponsors to pursue a hierarchical classification approach.
Dr. Barnes expressed skepticism about its necessity given the high accuracy already achieved and recommended focusing on physical context errors first.

He emphasized that manual rules (e.g., CP vs CQ postprocessing) might still be needed, especially when differences are not learnable from local context.

Next Steps: 
- Visualize and quantify the effect of attention weights.
- Deep dive into ambiguous atom types and misclassifications.
- Continue implementing penalty functions for chemically invalid or inconsistent predictions.
- Consider lightweight postprocessing for CP/CQ and similar pairs.
- Determine with sponsors which misclassifications are unacceptable vs tolerable.


--------------------------------------

# Week 12 

### Sponsor meeting 
Attendees: Dr. Reed Harrison, Dr. Rohith Mohan, Jeremy Millford, Brandon Robello, Yara Khoury  
Presenter: Brandon Robello  
Note taker: Yara Khoury  

The team presented the results of the D-MPNN model, which reached 99.5% accuracy. The architecture includes directed edges, learned atom and bond embeddings, and attention-based message passing.

We explained the directed edge mechanism where each message is passed from neighbor atom j to central atom i using indices such as (0,1), (1,0), etc. Dr. Mohan asked how source and destination atoms are defined and whether that assignment is dependent on the input molecule format. Brandon confirmed that the edge indexing is based on atom order, not format-dependent, and consistent for message passing.

There were follow-up questions regarding small performance bumps seen in training curves and whether this behavior was consistent across runs. Brandon noted that it was, particularly with around 19 epochs.

Misclassifications discussed included CD and CA atom types. Sponsors suggested checking the prevalence of each in the dataset and visualizing examples of correct and incorrect classifications to detect patterns. Dr. Mohan noted that these types are chemically distinct, and Brandon confirmed that additional featurization (e.g., bridgehead detection) has been implemented.

The team is still using random splits rather than stratified sampling. Sponsors noted that the current learning rate is aggressive and might limit the model's ability to learn from rarer atom types. They suggested experimenting with lower learning rates and that such trials can be done using a single fold instead of all five to save time. The D-MPNN currently takes about 70 minutes to train across all five folds.

Sponsors emphasized the importance of generalizability and recommended cross-validation for evaluating performance on molecules dissimilar to the training set.

Regarding external datasets, the SPICE dataset from the Cadera Lab was recommended. It is large (1.1M conformers) and used by OpenFF for training charge models. The team will explore using a subset of SPICE for evaluation.

Brandon presented learned embedding visualizations and attention score analyses. Dr. Harrison and Dr. Mohan asked whether the attention model was influencing results significantly. The team is still investigating this but has observed stratified learned embeddings and localized atom clustering based on attention outputs.

Several instances of misclassification involving nitrogen in aromatic rings were examined. One example included nitrogen with a +1 charge being confused with carbon due to similar bonding patterns. Sponsors advised considering how charge affects feature representation and whether additional contextual features could resolve these errors.

Dr. Mohan recommended further refining featurization, such as combining ring membership and aromaticity into a more connected representation. The team confirmed that those features currently exist as separate one-hot encoded inputs.

Sponsors encouraged saving model checkpoints routinely for comparative analysis and detecting overfitting. They also emphasized documentation and user accessibility moving forward. This includes:
- A complete set of README files
- Instructions on setting up environments and running examples
- A test run pipeline to recreate results
- Possibly using Docker to provide a containerized test environment

Regarding project milestones, sponsors noted that current progress on Milestones A and B is sufficient. Given the timeline, they advised prioritizing code cleanup, documentation, and usability improvements over continuing with Milestone C (model interpretability tools and visualizations).

The team was advised to:
- Share the code in its current state to receive feedback
- Focus on generating training curves, confusion matrices, and classification breakdowns
- Summarize model performance in a comparison table across baselines and custom architectures

Sponsors confirmed they will not meet next Friday. Instead, they proposed combining their next meeting with the regular mentor session at the same time as this one. They also agreed to review the current code and provide feedback.

-------------------------------------------
### Team meeting 

Date: Monday, April 8, 2025  
Attendees: Jeremy Millford, Brandon Robello, Yara Khoury  

Jeremy worked on implementing learning rate decay with a decay factor of 0.5. The team discussed the feedback from sponsors that the learning rate used previously may have been too aggressive. Jeremy will experiment with smaller learning rates, such as 1e-5, to see if it leads to more stable learning.

Brandon suggested trying the inverse of learning rate decay, gradually increasing the learning rate over epochs, to explore how it affects the model performance.

The team reviewed progress on the atom classifier, atom embeddings, and attention weights. In `GNNmodel.py`, the entire architecture is currently parameterized by a `hidden_dim` of 10x24.

They also explored the SPICE dataset, which contains 1.1 million conformations. The discussion focused on how to approach testing:
- Whether to randomly sample a portion of the data
- Whether to filter for organic compounds similar to those found in the ZINC dataset
- Since the ZINC dataset is mostly organic, the team decided to test both filtered and unfiltered samples from SPICE.

Following the sponsor meeting in the prior week, the team agreed to prioritize code clean-up. Brandon will add inline comments to clarify implementation logic, while Yara will write README files for all folders and subfolders. The goal is to finish documentation before Wednesday night to share the codebase with sponsors and Dr. Barnes.

The team also planned to visualize the learned attention scores, embeddings, and their effect on classification accuracy. They discussed either removing the attention mechanism to measure its effect or performing a more thorough analysis by graphing the attention weights layer-by-layer to see how they evolve throughout the model.

----------------------------

### Mentor meeting 

Date: Thursday, April 11, 2025  
Attendees: Jeremy Millford, Brandon Robello, Yara Khoury, Dr. Taylor Barnes  
Presenter: Brandon Robello

- The team presented updates on the custom D-MPNN architecture, which integrates directed edges, learned atom-pair embeddings, and an attention mechanism. The model achieved 99.8% accuracy on a 5-fold cross-validated test set, with 26 misclassifications out of over 18,000 atoms in the test set.

- The team showed a breakdown of the misclassifications. A common pattern was misclassification between CP and CQ atom types (bridgehead atoms in a biphenyl system) being predicted as CA (aromatic carbon). A bridgehead detection feature was added using RDKit’s molecule query system, followed by a one-hot encoding of whether the atom is a bridgehead.

- Additional feature added was electron withdrawing group (EWG) context for hydrogens. Many hydrogen misclassifications (e.g., H3 misclassified as H1) were found to be due to lack of explicit information about nearby EWGs.

- A 2-layer attention mechanism was implemented on top of the message-passing network. The attention value is calculated from the concatenated central atom, neighboring atom, and bond attributes, passed through an edge network and reduced to a scalar attention score through a multilayer perceptron with a sigmoid activation. This is used to weight the message.

- Brandon explained that he implemented the attention model quickly and informally in one session and would like to go back and systematically evaluate the effect of each component, including visualizing the learned attention scores.

- Dr. Barnes emphasized that if the attention mechanism is responsible for a measurable increase in accuracy, it could be a significant and potentially publishable result. He asked whether any other model they’ve seen used a similar approach and suggested that analyzing the attention’s contribution would be valuable.

- Slide 11 showed a breakdown of atom types in the test set and their misclassification rates. Dr. Barnes commented that at high accuracy levels (99%+), the remaining errors may be due to intrinsic ambiguity in atom typing. He suggested asking the sponsors which atom-type misclassifications are unacceptable versus which are tolerable or ambiguous.

- For CP and CQ atom types (both SP2 carbons in biphenyl systems), both were frequently misclassified as CA (SP2 carbon in a purely aromatic system). Brandon confirmed that their ring membership featurization currently flags whether the atom is part of a 3-, 4-, 5-, etc. membered ring but does not capture being attached to another ring system. Dr. Barnes suggested this missing contextual feature might explain the confusion and recommended improving how attached ring membership is represented.

- Dr. Barnes asked whether this type of structural context is currently available through the bond features. Brandon confirmed that bond features do encode aromaticity, but not attached ring information. Dr. Barnes suggested this might be added through new bond-level features.

- Dr. Barnes emphasized that analyzing what the model is missing for misclassified atom types (especially CD vs. CA and CP/CQ vs. CA) is key at this stage.

- For hydrogen atom types, Dr. Barnes asked if they were using one-hot encoding for ring membership and aromaticity. Brandon confirmed that they are currently separate features.

- Dr. Barnes noted that confusion often occurs near charged atoms and suggested looking into whether charge is fully represented in the feature set. He also asked whether nitrogen in aromatic rings is often misclassified, and if this may be due to models failing to capture the charge-dependent bonding behavior.

- Visualizations showed learned embeddings and t-SNE projections. Misclassifications were marked with X symbols and color-coded by predicted label. Dr. Barnes noted that the model appears to define clear embedding clusters for most atom types.

- Additional specific examples were shown of:
  - Carbon misclassified as nitrogen
  - Oxygen misclassified as nitrogen
  - Hydrogens misclassified when near EWGs
  - Conjugated rings misclassified as aromatic

- Dr. Barnes asked whether there is a one-hot feature that flags "I am aromatic" and whether it is being combined properly with ring membership flags. Brandon clarified that they are separated into distinct features but both are present.

- Dr. Barnes suggested that better integration of these features could help resolve edge cases.

- Dr. Barnes recommended showing absolute counts in confusion matrix cells, not just percentages. This would help in determining whether errors represent major trends or rare edge cases.

- The final slides showed PredRecord output, highlighting:
  - CD (conjugated SP2 carbon) frequently confused with CA (aromatic carbon)
  - C2 misclassified as nitrogen
  - Model errors may cluster around atoms near charged neighbors (e.g., nitrogen with +1 or -1 formal charge)
  - Hydrogen classification errors near aromatic rings or EWGs
  - Visualization showed that attention might be helping capture some of these contexts, though it needs further investigation

- Brandon noted that one of the main next steps is to finalize the codebase and prepare a usable user interface for external collaborators or sponsors. The team is working on improved documentation and restructuring the code to include a user-friendly wrapper.

- Dr. Barnes asked if the sponsors had given feedback on whether they want a command-line tool or a Python package. Brandon said they hadn’t specified and that sponsors mainly emphasized clear documentation, usage instructions, and example scripts.

- Dr. Barnes recommended including a script that demonstrates running the pipeline on test data and suggests creating a Dockerfile that reproduces a run from start to finish.

- GitHub Actions are not supported on Berkeley’s GitHub instance. Dr. Barnes encouraged using Docker to support reproducibility and reduce friction for new users.

- Final conversation points:
  - Sponsors confirmed that cross-category misclassifications are unacceptable. All other misclassifications should be assessed case-by-case.
  - Hierarchical classification (first predict element, then predict atom type) may be a worthwhile approach.
  - The team plans to send code to sponsors to get feedback on what they expect from a user interface and documentation.

- Next meeting with sponsors will be rescheduled due to availability conflicts. A joint session with both mentors and sponsors is being proposed for next week.

- Dr. Barnes offered to review the cleaned-up codebase once it's ready.

------------------
# Week 13 

### Sponsor Meeting

We did not meet with the sponsors for week 13. They were busy on Friday and asked us if it would be okay to skip. 

### Team Meeting

Attendees: Jeremy Millford, Brandon Robello, Yara Khoury

Jeremy shared updates on the stratified splitting logic. He is currently using 5 bins to stratify the dataset based on Tanimoto similarity. The previous version mistakenly used a single molecule’s similarity score, but the new approach explores using clustering (e.g., KMeans) along with K-Fold splitting to ensure chemically distinct molecules are distributed more evenly across folds. While the stratified models show slightly lower accuracy, they provide a more realistic estimate of model generalization. The team discussed training on one stratification and testing on another to further validate generalizability.

Yara worked on integrating the SPICE dataset. She implemented a script, `spice_to_sdf.py`, to load molecules from the HDF5 format, convert their SMILES and 3D coordinates into RDKit molecules, and save them as `.sdf` files compatible with our existing GNN and RF pipelines. The team discussed filtering strategies: either random sampling or filtering for molecules similar in atom count and composition to those in the ZINC dataset. Yara also worked on drafting the final report due in May.

Brandon completed a significant code refactor. He unified `MPNNdataset` and `GNNdataset` into one dataset class with a toggle for directed edges. The featurizers were similarly consolidated. A `BaseModelGNN` class was added to reduce redundancy between GNN variants. He also introduced a `modelengine.py` module to separate prediction and evaluation from training logic.

He created a new `analysis` directory to house tools for visualizing confusion matrices, embedding projections, and subgraph inspection. All model outputs now follow a standardized format via a shared output object. These changes enhance modularity and usability for future users.

The team also tested the impact of attention layers. Removing the attention mechanism slightly reduced accuracy from 99.57% to 99.49%, indicating limited influence. They decided to retain K-Fold cross-validation but reduce training epochs from 30 to 10 to avoid early overfitting and reduce runtime.

Brandon also suggested combining ring membership and aromaticity into a single one-hot feature. Jeremy is working on plotting ring membership distributions against misclassification rates to investigate whether this adjustment improves predictive accuracy.

### Mentor Meeting

Attendees: Dr. Taylor Barnes, Jeremy Millford, Brandon Robello, Yara Khoury  
Presenter: Jeremy Millford / Brandon Robello  
Note taker: Yara Khoury

Jeremy presented two high-performing D-MPNN configurations. The first used a 10-layer architecture with 256 hidden units and 1.4M parameters, achieving 99.9% accuracy. A more complex 15-layer model with 16M parameters also reached 99.9%. Stratified splitting work continued, with plans to visualize molecular clusters for better evaluation split distribution.

Yara demonstrated the SPICE dataset pipeline. Her script converts molecules from HDF5 format into RDKit-compatible `.sdf` files. She outlined plans to filter the dataset for ZINC-like molecules using atom count and composition.

Brandon shared major codebase refactoring updates. He introduced a modular design with `ModelEngine`, `ModelTrainer`, and `ModelOutput` modules. The model now returns a consistent output object containing logits, true labels, and metadata. The `analysis` folder isolates visualization and diagnostic tools.

He also compared training runs with and without attention layers. The attention-enabled model achieved 99.57% accuracy, while the simpler version reached 99.49%. Dr. Barnes noted that the small gain might not justify the complexity unless further interpretability gains are demonstrated.

Dr. Barnes reviewed the code and gave positive feedback. He suggested cleaning up unused branches, adding minimal test coverage using `pytest`, and including a Dockerfile for a reproducible demo. Since GitHub Actions are not supported on Berkeley GitHub, Docker would serve as the easiest reproducibility tool. He encouraged writing a script that reproduces results on a test molecule as a default pipeline demo.

Dr. Barnes reiterated the importance of minimizing friction: clean documentation, well-commented examples, and easily executable workflows. He encouraged finalizing README files and example scripts.

The team is on track with the roadmap. Next steps include finalizing the codebase, improving usability, continuing error analysis, and preparing polished documentation and evaluation tools.

------------------
# Week 14 

### Sponsor Meeting 
Attendees: Dr. Mohan, Jeremy Millford, Brandon Robello, Yara Khoury 
Date: Friday April 18 2025 

The sponsors had not yet reviewed the GitHub repository but agreed that a new, updated version would be shared after recent code clean-up.

Brandon presented updated results. Architectures explored during grid search continued to yield very high accuracy, suggesting that model architecture is likely not the limiting factor at this stage.

Attention-based analysis showed that models with attention had slightly smoother validation curves and higher confidence across predictions compared to models without attention. Sponsors noted that with attention, there appears to be more localized clusters of high-confidence predictions rather than uniformity across all atom types.

Brandon discussed Tanimoto similarity-based clustering attempts on the Zinc dataset. The dataset is highly homogeneous, making it difficult to isolate strongly distinct clusters. A major cluster contains a large fraction of molecules with simple hydrocarbon rings, and smaller clusters likely correspond to heavier element-rich structures. Work is ongoing to better balance data sizes across clusters for meaningful training and testing.

SPICE dataset exploration was also presented. SPICE contains a mix of molecules, including proteins, amino acids, and inorganic molecules like silicon- and calcium-containing compounds. Brandon sampled about 15% of the SPICE set and tested the Zinc-trained model. Despite some collapsing issues that filtered out some molecules incorrectly, the model still achieved 99.6% accuracy on SPICE. Retraining on SPICE itself yielded even higher accuracies near 99.9%.

The team reviewed the final project deadlines: final report by April 21, GitHub repository cleanup and Docker container completion by May 9. Deliverables will include a clean repo, PyTest scripts, Docker setup, and tutorial Jupyter notebooks.

Sponsors confirmed they would like to attend the final project presentation if possible and asked to be kept updated on dates and scheduling. Sponsors reiterated that the priority now is to finalize the code usability and documentation rather than explore additional model modifications.

### Team Meeting
Date: Monday 21 April 2025, 9:00AM PST 
Attendees: Brandon Robello, Yara Khoury, Jeremy Millford 
Note Taker: Yara Khoury 

The team discussed clustering analysis based on Tanimoto similarity scores. It turns out that the Zinc dataset is fairly chemically homogeneous, requiring a high similarity cutoff to form any meaningful clusters.

Brandon ran clustering by withholding one cluster at a time and training/testing across 10 clusters. He also explored the SPICE dataset, sampling approximately 15% of it (around 15,000 molecules) for testing. This dataset includes more diverse atom types like silicon and calcium, which introduced new challenges.

Initially, Brandon trained the model on the full Zinc dataset and tested it on the filtered SPICE dataset. However, there was a mistake in how atom type collapsing was handled, causing approximately 1/3 of the molecules to be filtered out incorrectly. Even with this issue, the model achieved 99.6% accuracy.

He reran the process correctly and trained the model directly on the SPICE dataset. A 5-fold cross-validation was performed, achieving nearly 99.9% accuracy, including good classification of new atom types like boron and silicon. Misclassifications were minimal, with only about 90 errors out of 80,000 predictions.

Brandon noted that handling multiple datasets with different label systems creates confusion and suggested that improving the dataset interface should be a priority for cleaner experimentation moving forward.

### Mentor Meeting 
Date: Thursday 24 April 2025, 9:00AM PST 
Attendees: Jeremy Millford, Brandon Robello, Yara Khoury, Dr. Taylor Barnes 
Note Taker: Yara Khoury 

Jeremy completed the Docker image and set up initial PyTest scripts. He is working on repository usage tutorials and preparing the presentation slides.

Yara finalized the written project report and is working on rewriting README files and creating an API guide for the repo. She also began building the first draft of the final presentation slides.

Brandon continued repository refactoring and analysis enhancements. Improvements include adding functions like Get_mol and AtomResult, adding visualizations for confidence scores, discrepancy maps, embeddings, and 2D molecule renderings. He also explored clustering the Zinc and Spice datasets using Tanimoto similarity, Butina clustering, and UMAP-based K-means clustering.

On the Zinc dataset (~7,000 molecules), the final MPNN model achieved 99.52% accuracy. On the SPICE subset (~15,000 molecules), the model achieved 99.88% accuracy. Leave-one-cluster-out cross-validation on Zinc also showed consistently high performance (>99% across folds).

The team asked Dr. Barnes for advice on better clustering methods to find weaknesses across chemical space and about better ways to interpret their clustering and performance results.

Final deliverable deadlines were reviewed. The project report was moved up to April 21, 2025. The GitHub final repo delivery is due May 9, 2025, and must include PyTest scripts, Docker container, and tutorial notebooks for dataset ingestion, model training, inference, and analysis.

# Week 15 
### Sponsor meeting
The team presented updated clustering results using the ZINC dataset. We attempted to separate the data into chemically distinct clusters using Tanimoto similarity, but the results showed that the dataset was too chemically homogeneous for clean separation. Despite this, the model achieved consistent 99% accuracy across all clusters. Dr. Reed noted that this consistency is a positive result, and that reporting test accuracy per cluster would strengthen our conclusions.

Dr. Mohan inquired about cross-element misclassifications in these clusters. The team confirmed that none were observed in this experiment, indicating strong performance and element consistency even across diverse chemical groups.

Discussion followed regarding how our model compares to Antechamber. It was suggested that some of the “errors” our model made might reflect inaccuracies or ambiguities in the Antechamber-generated labels. This raises the possibility that our model might be outperforming Antechamber in ambiguous regions of chemical space. However, the team acknowledged that without expert chemical validation, it is difficult to confirm this definitively.

Dr. Mohan encouraged exploring this further and noted that even if Espaloma and Antechamber are based on empirical rules, our learned featurizations may better capture underlying chemistry. If reproducibility and usability are taken into account, our pipeline may offer practical improvements over existing tools.

For the upcoming presentation, the sponsors encouraged us to:

- Clearly frame our results in comparison to Espaloma’s reported performance

- Emphasize that we surpassed expected baselines

- Highlight at least one detailed misclassification case with chemical reasoning

- If time permits, include a brief overview of the evolution of our model architectures

- Frame our approach as a way to improve Antechamber—not replace it

- Note our extensibility: adding new atom types requires retraining, not rule-writing

- Lastly, we discussed the final deliverables. These include:

- Docker packaging with a test script

- Usable Jupyter notebooks for dataset handling, model inference, and visualization

- A cleaned, documented codebase

The sponsors expressed interest in attending our final presentation, pending scheduling.

### Mentor meeting
We did not meet with Dr. Barnes this week. 

### Team meetings
This week the team primarily focused on preparing the final project presentation. We met twice—once on Wednesday and once on Thursday—to collaborate on slide content, structure, and visualizations. During these sessions, we finalized the presentation slides and began practicing our delivery. The focus was on clearly communicating the motivation, methodology, results, and implications of our work, as well as ensuring a smooth and professional team presentation.
