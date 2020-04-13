This wiki page is where team hooper discuss our decisions for project 3 to answer the questions on the deon ethics checklist. For this project, specifically for the data collection section of the checklist, we are going to answer the questions as if we are working with the pharmacy school here at UGA to collect the data and develop a neuron detecting algorithm. The individual human beings in our study are from a vast variety of backgrounds and cultures. Before they begin, they will fill out a consent form informing them of any potential risk from getting these scans. They will also be informed about the data that will be collected about them and reassured that only the people within the study can access it.

## A. Data Collection
 - [x] **A.1 Informed consent**: If there are human subjects, have they given informed consent, where subjects affirmatively opt-in and have a clear understanding of the data uses to which they consent? 
      - Each subject in this study had to sign a consent form that explained the purpose of the study, the data that was going to be collected and stored, and how the data will be used to help with this research. 
 - [x] **A.2 Collection bias**: Have we considered sources of bias that could be introduced during data collection and survey design and taken steps to mitigate those?
      - The group has addressed these potential sources of bias such that we would not turn away an individual due to any illness or physical differences. 
 - [x] **A.3 Limit PII exposure**: Have we considered ways to minimize exposure of personally identifiable information (PII) for example through anonymization or not collecting information that isn't relevant for analysis?
      - We have assigned unique identifiers to allow the relevant data collected to be associated with the correct collections of images, but irrelevant data will not be associated with the identifiers. I.e. name, address, and any other information that can directly link to a human being. This information is irrelevant because it does not play into the identification of neurons, also leaving out this information alleviates any potential sensitive information to be released.
 
## B. Data Storage
 - [x] **B.1 Data security**: Do we have a plan to protect and secure data (e.g., encryption at rest and in transit, access controls on internal users and third parties, access logs, and up-to-date software)?
      - The data will be stored on the GCP in their private storage buckets. We would control access to the data by only allowing certain accounts to view. If anyone needs temporary access to the data, they can view and edit for as long as their awarded temporary access allows them. 
 - [x] **B.2 Right to be forgotten**: Do we have a mechanism through which an individual can request their personal information be removed?
      - Yes. The individual will be allowed to request to remove their data if they wish regardless if they signed the consent form.
 - [x] **B.3 Data retention plan**: Is there a schedule or plan to delete the data after it is no longer needed?
      - Yes. Once this project for the pharmacy school is over, the data will be removed and relieve the pressure of any unethical actions. 

## C. Analysis
 - [x] **C.1 Missing perspectives**: Have we sought to address blindspots in the analysis through engagement with relevant stakeholders (e.g., checking assumptions and discussing implications with affected communities and subject matter experts)?
      - We have consulted the potential blind spots with our fellow colleagues from the Pharmacy School here at UGA. Releasing the results but not releasing the model and data itself will prevent any outsider using it for any self-gain. 
 - [x] **C.2 Dataset bias**: Have we examined the data for possible sources of bias and taken steps to mitigate or address these biases (e.g., stereotype perpetuation, confirmation bias, imbalanced classes, or omitted confounding variables)?
      - The data does not contain anything that could be pieced together to place a name and person to the data. 
 - [x] **C.3 Honest representation**: Are our visualizations, summary statistics, and reports designed to honestly represent the underlying data?
      - The summary statistics are honest representations of the underlined data. Training and testing the model multiple times to reassure that the one-time-result was not by chance. We also provide images of different outputs of the preprocessed data. Demonstrating the actions we took and approaches which seemed valuable at the time. 
 - [x] **C.4 Privacy in analysis**: Have we ensured that data with PII are not used or displayed unless necessary for the analysis?
      - The data and results that are displayed have no information or metadata that could be used to identify any person that participated in this study.
 - [x] **C.5 Auditability**: Is the process of generating the analysis well documented and reproducible if we discover issues in the future?
      - Yes. The program has descriptions of each command line argument and also further descriptions of the application within the wiki. The code has been compiled into one main python file that takes care of extracting, saving, preprocessing, training, testing, and returning the results file. 

## D. Modeling
 - [x] **D.1 Proxy discrimination**: Have we ensured that the model does not rely on variables or proxies for variables that are unfairly discriminatory?
      - The model is trained solely on multiple samples of images. These images have no data attached to them that could cause any discrimination, or rely on any other variables that could single out any one or one culture.    
 - [x] **D.2 Fairness across groups**: Have we tested model results for fairness with respect to different affected groups (e.g., tested for disparate error rates)?
      - With our data being brain scans of humans, we would be interested if there does exist any unfairness across cultures. This is always one important questions to address before any project release, thus regardless if we as a group believe there is a chance for disparate error rates, it is our duty to check.
 - [x] **D.3 Metric selection**: Have we considered the effects of optimizing for our defined metrics and considered additional metrics?
      - For deep learning models: precision, recall, inclusion, and exclusion are the most appropriate and cover different aspects of the model's performance. They account for how well the model is selecting it's labels and how poorly it is performing. 
 - [x] **D.4 Explainability**: Can we explain in understandable terms a decision the model made in cases where a justification is needed?
      - Yes, the group addressed different aspects of the model such that if there is any need to recall and explain a decision the model made.
 - [x] **D.5 Communicate bias**: Have we communicated the shortcomings, limitations, and biases of the model to relevant stakeholders in ways that can be generally understood?
      - The creators that developed the deep learning model have discussed the shortcomings and potential limitations 
that are at risk with these models with a language they can understand. 

## E. Deployment
 - [x] **E.1 Redress**: Have we discussed with our organization a plan for response if users are harmed by the results (e.g., how does the data science team evaluate these cases and update analysis and models to prevent future harm)?
      - The team will take the response by the users and see for ourselves and also try and replicate the same results. If true, we will take necessary action to examine the reasons and deploy a more accurate and well-rounded model. 
 - [x] **E.2 Roll back**: Is there a way to turn off or roll back the model in production if necessary?
      - Yes, thats the reason for version control. If there becomes some issues with a new release, such as a model that discriminates, then the team will take necessary actions.
 - [x] **E.3 Concept drift**: Do we test and monitor for concept drift to ensure the model remains fair over time?
       - As a group we did not test for concept drift as that the identification of neurons will not change over time for human beings. Addressing the potential issues that we are not compliant with any misuse of the model to create any medicine or weapon to harm any human being in anyway. 
 - [x] **E.4 Unintended use**: Have we taken steps to identify and prevent unintended uses and abuse of the model and do we have a plan to monitor these once the model is deployed?
      - We have included a section in the README file that addresses that this model is not to be used for any attempts to harm or put any person at risk. This model is used to purely be used in order to better science and medicine. 