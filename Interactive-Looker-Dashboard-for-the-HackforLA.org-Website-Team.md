## Background Info


Timeline: ...

Partners: Kimberly Tan

Tools Used: Jupyter Notebook, Libraries/packages (requests, pandas, json), [GitHub REST API documentation](https://docs.github.com/en/rest?apiVersion=2022-11-28)


## Objective

The purpose of this project was to create an interactive dashboard in Google Looker for developers to see number of issues per complexity level and their status in each project board column. The dashboard can be updated automatically and allows issues to be filtered by complexity, role, and progress labels, in order to review the overall status and anomalies detected among issues. 


## Process

The high level process overview is as follows:

1. Create a GitHub token to maximize REST API requests allowed per hour 
![github_token](https://github.com/hackforla/data-science/assets/78316116/7a56fce0-1be2-4fcc-ab53-2736cd415ec4)

2. Use Python to retrieve data from GitHub using GitHub REST API
![data_retrieval](https://github.com/hackforla/data-science/assets/78316116/abffb627-e1e6-4836-9062-ba405bf8ee9a)

3. Explore the retrieved data
![data_analysis](https://github.com/hackforla/data-science/assets/78316116/4dd6bd67-c899-4fca-82b6-9ab1a0030b82)


4. Design the dashboard and datasets needed
![data_cleaning](https://github.com/hackforla/data-science/assets/78316116/8473bd99-c3b9-4049-bad6-e039c3cfdd2c)

5. Clean and manipulate data to create datasets
![nested_data](https://github.com/hackforla/data-science/assets/78316116/d5a45943-11f8-4b51-b4ce-1c07836f8eaf)

6. Use Google Developer Console and Google Sheets API to populate blank Google Sheets with Python DataFrame
![populating_google_sheets](https://github.com/hackforla/data-science/assets/78316116/20de2b17-7b6d-4726-87d0-711bdf79659a)

7. Connect Google Sheets to the Looker dashboard
![connect_google_sheets](https://github.com/hackforla/data-science/assets/78316116/e7f95d73-02db-4bed-a5bf-6b55dc922011)

8. Create the Looker dashboard
![issues_dashboard](https://github.com/hackforla/data-science/assets/78316116/99d9fc13-c6c1-41e6-88ac-1d1ae2b3b3d3)

9. Check the accuracy of data and metrics in charts
![update_data](https://github.com/hackforla/data-science/assets/78316116/7010ff8a-4acb-417d-a4bd-f0ef05503151)

10. Set up GitHub Action to run scripts on schedule and on-demand

![git_hub_on_demand](https://github.com/hackforla/data-science/assets/78316116/bed3be44-3957-482d-a0c2-a57f1cdcaf59)


## Results/Deliverable

Interactive Looker dashboard that tracks the number and status of issues in specific columns of HackforLA’s GitHub Kanban project board and detects anomalies, making life for developers a little easier! 

![overview](https://github.com/hackforla/data-science/assets/78316116/b09a95a6-2066-47f3-b7ab-55e0975e7160)


## Links to Project Files

* [Interactive Looker Dashboard](https://lookerstudio.google.com/reporting/f42df1c1-99df-4fa1-b719-7e135168bfa3/page/e1JSB)
* [Project Presentation](https://docs.google.com/presentation/d/1hZCNMZewl4L_so1ceGMOuP0mTbaBkUuwzAbBPgcGYfU/edit#slide=id.g255f54bdb33_0_65)
