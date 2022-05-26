### Overview
Project to create a scraper to get information from builtwith.com on technologies used by 99 neighborhood council website.

### Optional
Automate scrape job to run periodically.

### Requirements
* Be able to run script on demand
* Gather the following information
  * Name of Tech on each NC site (their entire site, not just the homepage)
  * URL of Tech
  * Category of Tech
#### Nice to have (if not provided, we can do it ourselves with data above)
  * Total NCs using Tech
  * Total Catagories

#### History
- 2021-07-01 New issue created https://github.com/hackforla/data-science/issues/44
- 2021-07-08 Accessing the API didn’t return the info required for the project, so we will use selenium to scrape
- 2021-08-09 Sophia ran a video tutorial session on scraping with Selenium and shared some starter code.  Next steps is for the person assigned to issue to parse the output into a usable format and save it as a file
- 2021-08-30 Abe joined as the Cop PM and said he would get up to speed and then move the issue forward.
- 2021-09-13 Rajinder assigned
- Rajinder creates script for webscraping for all websites. It includes a dockerfile and produces a json file as its output.  He adds code to DS repository
- Sofia helps Rajinder sort out the API rate limitation problem by having the script only hit the API once every 30 seconds.
- Rajinder updates his person version of the script
- Currently waiting for him to update DS repository with changes (in the meantime Ryan has saved the code from Rajinders repo, just in case).
- Willa updated Rajinder's script to also include tech URL and tech category

### Artifacts
[OCS: Builtwith data on 99 NCs technologies](https://docs.google.com/spreadsheets/d/1gvlBd-tragQmT1oblX560-EWbDXYzrcqVDUhyIzHWa0/edit#gid=1851194011)

[Updated spreadsheet, OCS: Builtwith tech_table](https://docs.google.com/spreadsheets/d/1IDpVrv6kr06nvbr3nI09933gFdePukhvB5J39XruwAA/edit#gid=151164025)


### Resources/Instructions


#### External Tools
- Builtwith
  - https://builtwith.com
  - [builtwith API](https://api.builtwith.com/)
    - API limitations: Some sites, are resistant to being crawled (WordPress, for instance https://atwatervillage.org/calendar/). So what we need is a list of all the sites that can't be put through the sitemap maker.  See notes about WordPress site crawling: https://community.funnelback.com/knowledge-base/implementation/Gather-And-Index/integration/crawl-wordpress-sites
- Selenium
  - [Selenium Scraping Tools - see branch](https://github.com/hackforla/data-science/tree/selenium) 
- Docker

#### Tutorial 
- [Selenium/Docker, made by Sophia](https://drive.google.com/drive/folders/1t3AO2A8uOcKYrTGKuEzMLnsZPdPUo9Si)

### Project input (data)
- [Target Website List Here](https://docs.google.com/spreadsheets/d/1V5cOCwABGNsvp715EL-SIRklcknEJB-hj4Mtjl8zMpw/edit#gid=845441322) - this is one tab on a larger analysis workbook.

### Project output
- [ Data Science wiki, 99 NC project](https://github.com/hackforla/data-science/wiki/99-Neighborhood-Council-Websites-Technologies-Used-Analysis)
- [Spreadsheet of Rajinder's script results](https://docs.google.com/spreadsheets/d/1gvlBd-tragQmT1oblX560-EWbDXYzrcqVDUhyIzHWa0/edit#gid=1851194011)
- [Spreadsheet of updated script results](https://docs.google.com/spreadsheets/d/1IDpVrv6kr06nvbr3nI09933gFdePukhvB5J39XruwAA/edit#gid=151164025)

#### Rajinder's code
- [code on data-science repo with Rajinder's code](https://github.com/hackforla/data-science/tree/main/311-data/webscraping) - this will need to be moved to another directory.  It has nothing to do with 311.  Its a project for Open Community Survey
- [Rajinder's personal repo](https://github.com/rajindermavi/Webscraping) - this seems to be updated more recently than the one on data-science.

#### Related issues
##### Open Community Survey
- [NC data scraping task for web technologies open-community-survey/#25](https://github.com/hackforla/open-community-survey/issues/25)
- [Conduct analysis of 99 NC website technologies open-community-survey/#52](https://github.com/hackforla/open-community-survey/issues/52)
##### Data Science Community of Practice
- [Builtwith API Project data-science/#44](https://github.com/hackforla/data-science/issues/44)
---
### Past Collaborators
```@akibrhast, @ava li, @Sarah Williams, @wendywilhelm10 @rajindermavi @ShikaZzz  @JessicaFB @Poorvi Rao```

### Current Collaborators
```@kalyaniraman, @akhaleghi, @ryanswan @salice```