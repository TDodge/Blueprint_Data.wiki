# Overview

The first datasets we will add to our proof of concept are from SEC S-1 forms. Companies usually file S-1 forms in anticipation of going public or for stock offerings. These forms contain financial statements from when the company was private, as well as metadata about each company that can be used for industry level analysis and for joining with other data sources. The financial data in the S-1 forms is difficult to extract and not widely available. Our goal is build a Python program that programmatically extracts data from these forms, effectively stores it in a database and creates a database environment that enables enrichment with other datasets, compelling analysis & visualizations.

More info on S-1 forms: https://www.investopedia.com/terms/s/sec-form-s-1.asp

## Pre-build Notes

- Not many filings offer the XBRL view with the excel file option. Should focus on .html files
- Low-Revenue / Holding Companies / Blank Check companies don't always provide complete financial statements. *These companies most likely not relevant and should be excluded from our analysis
- Most filings in the sample have a link to the "Table of Contents" in their .html files, which in turn contains a link to the "Financial Statements" section of the form. Can use these links to effectively navigate the .html file during programmatic data extraction
- "S-1A"s are quite common amendments to original S-1 filings and there are ~53k of these filings available since 1994 vs. ~23k S-1 filings (source: https://sec.report/Document/Header/). We will ignore these filings for the initial build, but may want to investigate if there is useful supplemental info in the S-1A's or if the financials differ materially from the original S-1's

## Sources

**1) SEC website: https://sec.report/Document/Header/**

_Description_
* Slow response on this page for queries with large results, but can send requests for each date using the "Filing Date" field and loop through each desired date and add to URL parameters for each request - i.e. "https://sec.report/Document/Header/?formType=S-1&date=2020-10-09#results". Extracting these fields can be done using a Scrapy web scraping program.

_Fields_
* **_file_link_** - Provides URL path to S-1 form that contains a unique identifier for the form. *Note - this link does not lead directly to a .html file, which is the ideal format for parsing, so an additional step is needed to get the .html file. We will cover this later
* **_form_type_** - For initial build we will keep this value as "S-1"
* **_company_name_** - Text value that contains company name. *Note- company name is subject to change over time and it is better to use the CIK identification number for each company, which is provided in the "company_link" field
* **_company_link_** - Provides a link to SEC company pages that contains company description and a repository of all forms filed by the company
* **_filing_date_** - Date the form was filed

_S-1 File Extraction_

The Scrapy program used to extract details from the SEC website and store them in a database can be found here: https://github.com/TDodge/Blueprint_Data/tree/main/s1

**2) 3rd Party API: https://sec-api.io/**

_Description_
* This 3rd Party API provides details around SEC filings and also financial statement data from 10-Qs & 10-Ks via API. In addition to the fields above, there are supplemental fields available such as ticker, IRS number, SIC (Standard Industrial Classification) and a link to the S-1 form as a .html file. *During testing it was discovered that this API only provides 200 results per API call. An email was sent to ask about ideal solution for bulk download, but in the meantime will come up with a program that loops through and makes multiple API calls to capture all of the historical S-1s.

_Fields_
~~~ JSON
{
   "id":"2e59e173970182ccf651997a5258abba",
   "accessionNo":"0001607062-16-001094",
   "cik":"1683131",
   "ticker":"",
   "companyName":"Genesys Industries, Inc.",
   "companyNameLong":"Genesys Industries, Inc. (Filer)",
   "formType":"S-1/A",
   "description":"Form S-1/A - General form for registration of securities under the Securities Act of 1933: [Amend]",
   "filedAt":"2016-12-23T16:53:18-05:00",
   "linkToTxt":"https://www.sec.gov/Archives/edgar/data/1683131/000160706216001094/0001607062-16-001094.txt",
   "linkToHtml":"https://www.sec.gov/Archives/edgar/data/1683131/0001607062-16-001094-index.htm",
   "linkToXbrl":"",
   "linkToFilingDetails":"https://www.sec.gov/Archives/edgar/data/1683131/000160706216001094/genesys112916forms1a4.htm",
   "entities":[
      {
         "companyName":"Genesys Industries, Inc. (Filer)",
         "cik":"0001683131",
         "irsNo":"300852686",
         "stateOfIncorporation":"FL",
         "fiscalYearEnd":"0630",
         "type":"S-1/A",
         "act":"33",
         "fileNo":"333-213387",
         "filmNo":"162069274",
         "sic":"3442 Metal Doors, Sash, Frames, Moldings &amp; Trim"
      }
~~~

_S-1 File Extraction_

The python script that uses a loop to store all S-1s from the above API can be found here: https://github.com/TDodge/Blueprint_Data/blob/main/s1_api.py

## Data Extraction

- Determine location of financial statement table in .html files using "Table of Contents" link and/or Financial Statement section header
- Extract table body that contains financial data
- Load the table body into a pandas data frame
- Clean the data frame to ensure data quality and completeness
- Create script to loop through S-1 forms and repeat this process
- *Note - My hypothesis is that there will be some difficulty in creating a data frame template that extracts clean data from the .html tables as these tables are not uniform. Will provide details on this step once working on it and hopefully there are repeatable patterns that can be handled by code and don't require manual intervention

_Resources_
- https://www.youtube.com/watch?v=UAOg6N85WGc&ab_channel=PythonicAccountant
- https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.to_dict.html
- https://sec-api.io/sandbox - Updated list of all S-1 filings w/ links
- http://rankandfiled.com/ - Visualizations and data exports from SEC filings
- https://pypi.org/project/sec-edgar-downloader/


