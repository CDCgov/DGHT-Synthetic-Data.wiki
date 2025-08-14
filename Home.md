Welcome to the DGHT-Synthetic-Data wiki!

DGHT Synthetic Data uses R to generate PEPFAR focused realistic, fake patient-level data.  It uses MER indicator disaggregated results to inform demographic and health related record distribution.  For example, the proportion of males and females in the data set is based on the sex distribution of TX_CURR for the country.  Our mission is to output high-quality synthetic, realistic but not real, patient data and associated health records covering every aspect of HIV service delivery. The resulting secondary data can be used for a variety of purposes. (recommended citation: ?).  Country specific look up data sets increase the utility for an individual country, and use specific customizations allow the data set to be tailored for uses, including:
> 1. Testing the integrity of data flow between data systems
> 2. Preparing clinical or program specific data for analysis projects
> 3. Generating training data for user or machine learning sessions

The [Synthetic-Dataset-SOP.docx](https://github.com/user-attachments/files/21775435/Synthetic-Dataset-SOP.docx) describes the steps taken to generate the synthetic data set.

Definitions and rules for each column are available in the [Synthetic Data Columns.xlsx](https://github.com/user-attachments/files/21775844/Synthetic.Data.Columns.xlsx).  Columns classified as testing (testing_variable = Y) must be included when using the synthetic data to test the integrity of the flow of data.

To contribute, including new code and bug-fixes, please follow the [fork-and-pull-request model](https://docs.github.com/en/get-started/quickstart/contributing-to-projects);