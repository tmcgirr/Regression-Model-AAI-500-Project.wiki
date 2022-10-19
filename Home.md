Welcome to the AAI-500-FA22-Project wiki!
Overview
Using a database of 300 San Diego Home listings we will:
Load a dataset of 300 rows that have San Diego residential real estate listings
Run a normal distribution of listings
Categorize into area: Zip Codes
Rank the Zip  Price Per SF
Run calculations to identify the means of price per square foot per zip code, and the variances of each. In addition calculate the percent differences in the price per SF between the different areas. 
Create a hypothesis about the Price Per SF in different Zip Codes
Create a base price per SF by Zip Codes
Load a fresh set of data and validate if the hypothesis is True or False
Report findings
Goals/Strategize
How are we going to import this data?
The dataset is in the form of a csv file. We need to normalize the data (ETL Process)
Identify the fields
Categorize the fields
Drop any fields not used
Correct/normalize any findings
Import csv file via Python
What are we looking to do with the data?
Create the Independent Variables: LOCATION:Zip Code
Create the Dependent Variable: $/SQUARE FEET
Show $/SQUARE FEET by ZIP OR POSTAL CODE distribution
Rank Zip Code by high to low on $/SQUARE FEET
Find the Mean for each $/SQUARE FEET by its ZIP OR POSTAL CODE
Find the Mean Deviation within each ZIP OR POSTAL CODE
Find the differences in percentages from the different Means
Establish a $/SQUARE FEET range per ZIP OR POSTAL CODE(This is to be used to create a BOV for clients)
Create an Hypothesis: H0: The top ranking ZIP OR POSTAL CODE will have a Mean Greater Than….(findings)
How are we going to do this?
We will import the Dataset
We will then normalize the data based on the work done prior to identify requirements
We will run Distribution formulas to set the data and test the data as we have identified
We will create Plots to visualize the findings
We will run regression testing on the trainer dataset 
We will run regression verification on the test dataset
Complete documentation
All will be done in Python code
What are the resources we will use?
The Team 4 people
Python
Excel
Web research as needed
Brainstorming on all issues
(Adam): I suggest playing with the ‘Price per SF’. There is a lot we can do with this: a. Find the zip code with the highest mean for this field. b. Find the sd for this zip code. c. Do an H0 hypothesis about any new houses coming to a new listing in this zip code will be at a certain per SF price range. We can create a second data set with newer data from what we have to reject or not the H0.
This can all be done pretty easy with Python…I hope… and I can get a new data set for the H0 if we go that route.
We will need to think about the regression testing …any thoughts? I was thinking of the standard Linear, maybe a multiple if we want to take into consideration the age of the house along with the zip code/area. ?
Thinking we might bring in another Dataset with a newer home sales listing and that can be the dataset we run the H0 against to prove.???
Set timeline
Twice to Three times a week meeting
Start the Project Scope documentation: 10/6/2022
Start meetings: 10/10/2022
Dataset import: 10/12/2022
Run Distribution codes: 10/16/2022
Test Results and plots: 10/18/2022
Finalize the code: 10/20/2022
Test: 10/20/2022
Finalize documentation and presentation: 10/22/2022
Final submission: 10/24/2022
Set Tasks to team members
Trevor: Coding and Team representative
Ike: Research and Testing
Adam: Strategizing, Documentation, and Research
Business Need
Triumph is a Southern California Real Estate Agency with seven offices in various cities. We are looking to open a new office in San Diego and to capture at least 20% of the current Market listings in the residential brokerage. 
We have a successful working system which pairs types of properties with real estate agents based on their expertise and skill level. 
Normally from our past experiences in different cities we work in, we have seen a normal distribution for home pricing based on their location, with some outliers.
Our system is based on a few logics:
Any lower tail outlier we assign to an analyzing team that specializes in distress properties to evaluate the reason for the low price, and then based on the finding the properties are paired to the agents that specialize in distress properties if that is the case, or to juniors in case it’s just a low worth property.
The higher tail outliers are normally large to mansion style homes in which we have agents that specialize in these types of homes and they are immediately assigned to them. (These outliers are not many and are not our main focus)
The rest is where most of our work is concentrated on and where we need to work on our hypothesis which is: “The price of a house per square foot has a direct relation to the neighborhood it is in. The better the area, the higher the price Per SF is.”
Based on these findings we assign the homes to the appropriate real estate agent. The more expensive areas require a more experienced agent. Note that this is important for us to list the more expensive areas as this helps create a more exclusive reputation and assists the brokerage in getting listings in all areas.
First, we need to identify the location (Zip Code) and then rank them by price range per SF. 
Secondly, we need to analyze if there is a certain percentage of difference between the locations so we can hypothesize on the expected listing price for homes based on the area. This is vital for the firm as we can use this as a basis for creating a Broker’s Opinion Of Value (BOV) for the potential clients. (Report of finding is to include a Spreadsheet style report with neighborhood names ranked from high to low. Also to include Scattered Chart or equivalent. 
Third, is to load a fresh dataset to do regression of the hypothesis and validate or reject.

Design
Develop the overall design for the project
Doing all in Python
Load the dataset
Normalize the dataset
Code X axis as: ZIP OR POSTAL CODE
Code Y axis as: $/SQUARE FEET
Calculate the: (DONE)
The n for each ZIP OR POSTAL CODE
The Mean (Ym) for $/SQUARE FEET
The SD for each Ym
The percent difference between the Ym from the different ZIP OR POSTAL CODE
Set coding framework to start: DONE
Assign tasks: DONE
Follow the setup of requirements from Course Plan:DONE
Go Live
Activate the code
Regression testing: Fit a model 
Take a video of this: Let’s individually video what we do (short clips) and later we can put together to show the entire flow of work. 
Explain the regression process: Show the check for correlation, the verification of what we chose.
Plot the regression model with the R^2 table etc.
Create a presentation for this, if PP or/and Video:
Explain the Project
The Dataset
The Fields in the data and the ETL process
The Goal of testing: The Prediction
The Data tested
The Hypothesis H0 vs. H1
The Regression used and the description of the Analysis
Finalize the findings
(Modifications as needed)

Final Submission
Team approval-Review
Final Submission to the Professors: By 10/24/2022


Scope of Work
10/6/2022:
We began to plan the scope of the project and introduce ourselves
10/7/2022:
We began the project plan build out:
Define the resources required
Start a Project Plan documentation
Identify the Team Rep
Identify the tasks roles within the team
Download the Dataset: San Diego Home Listing from Redfin (300)
Setup a shared GitHub repository
Setup a Google Docs: Start the Project Management and documentation 
Setup a Slack Team
Setup a Video Conferencing schedule
10/10/2022:
First team call:
Strategize the business need
Strategize the project scope
First action plan: Real Estate Agency opening in San Diego
10/11/2022:
Work on Python code
Work on Project Scope documentation
R&D work 
10/11/2022:
Second team meeting:
Review current code progress: Trevor presenting 
Evaluate alignment with the business requirements
Discuss obstacles
Continue to assign team tasks as needed
10/12/2022:
Third team meeting:
Review current code progress
Refine the reports: Highlight the IV and DV sections: Trevor
Verify the results: Ike
Update reports and documentation: Adam
Set a verification sheet in Excel: Adam
Set the DV base values per Zip Code: Trevor
10/14/2022:
Fourth team meeting:
Review current code progress
Approve the graphs
Approve the numbers
Discuss the final presentation method and brainstorm ideas
Research outlier
10/16/2022:
Fifth team meeting:
Review current code progress:
1.1: Importing the Python libraries: Done
1.2: Importing The Dataset: Done
1.3: Initial Data Summary: Done
1.4: Data Cleaning: Done
2.1: Dataframe Information: Done
2.2: Dataframe Description: 95% In the comments add more info about what the results mean
2.3: Dataframe Visualization: Done
2.4: Dataframe Insights: Done
2.5: Dataframe Visualization (Grouped): Done
2.6: Convert Categorical Data to Numeric: 95% Explain why?
2.7: Setting IV and DV: Done
2.8: P.D.F: What does it mean?, Q-Q Plot: Done
3.1: Importing Libraries: Done
3.2: Splitting the Dataframe: Done
3.3: Dataframe Modeling: Done
3.4: Fitting Model: Done
4.1: Model Score: 95%: 0.89 is a good score?
4.2: Visualization (Actual vs. Predicted): Done
4.3: MAE, MSE: What does do for us, explain connection
5: Model Prediction Test: Done
6: Conclusion: We need to organize the information along with the need, and create the Hypothesis 
H0: for Xi=92122 y>=828, H1: y< 828
H0: for Xi=92067 y>=840, H1: y< 840
H0: for Xi=92037 y>=889, H1: y< 889
H0: for Xi=91942 y>=485, H1: y< 485
H0: for Xi=92127 y>=579, H1: y< 579


Discuss outlier: Completed; Decision to leave it as it shows the TRUE to the mansion style properties that can show up and need to be delegated to our exclusive agent services. 
Approve completed codes
Schedule final presentation reports


