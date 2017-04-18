# SOI Desgin

## Data Orgnaization

Entities:

* Organization
* People
* Investment
* Merger / Acquisition
* Patent (or invention)
* Media Mention


To break up Organizations I split them into these main types:

* Research Institution
* Investment Firm
* Bank
* Corporate Company
* Technology Transfer organization
* Association
* Government Agency
* Development support organization
* Business Incubator
* Science/ Technology Park

These are mutually exclusive so choosing 1 is fine. Each of these can have a sub-type so we can have Research Institutions types:

* University
* Non University Research Institution
* Medical Institution
* Technical University
* University of Applied Sciences
(Although I am not convinced this is needed, these could also be just types).

These are what Organizations do:

* Spin off an Org
* Partner with another Org
* Acquire another Org
* Invest in an investment
* Receive money from an investment
* Apply for a patent
* Acquire / Merge with another org
* Get Acquired / Merge

So based on these things they can do you could have a list of:

* Spun-off Organizations
* Organizations that Spin Off orgs
* Investors (Orgs that invest)
* Investment Receivers
* Partners 
* Acquirer of Orgs
* Acquired Orgs
* Merged Orgs
* Patent Holder Orgs 

Any Org could be one or many of these things. 

Here are what People can do:

* Found a company
* Sit on the board of a company
* Invest in an investment 
* Advise on an investment
* Invent an invention/patent
* Work for an Organization

So based on these things they can do you could have a list of:

* Employees (people who work for an org)
* Inventors
* Founders
* Advisors
* Investors
* Board Members

Any person could be one or many of these things.

We also have in Investments, Merger / Acquisitions, Patents and Media Mentions. Which can also be shown in lists based on their properties.

So, we have the following on the Main Nav:

* Research Institute (Orgs that spin off companies)
* Spin Offs (Orgs that are spun off)
* People
* Investments
* Mergers & Acquisitions
* News
* Organizations (All other Orgs)

These are Listings of the Entities with pre-packaged filters based on properties and relationships. We can add other filters so you can create your own views.

Filters by Nav Listing:

* Organizations
	- Type / Sub-Type
	- Products Category
	- Industry / Sector
	- Areas of Technology Application
	- Phase of Development
	- Business Model
	- Areas of Expertise

	- Spun-off Organizations
	- Organizations that Spin Off orgs
	- Investors
	- Investment Receivers
	- Partners 
	- Acquirer of Orgs
	- Acquired Orgs
	- Merged Orgs
	- Patent Holder Orgs 

* People
	- Areas of Expertise 
	- Inventors
	- Founders
	- Advisors
	- Investors
	- Board Members

There are "profile" views of the Entities:

* Org
* Person
* Investment 
* Media Mention
* Patent

We could also have detail views of the relationships if they have data:

* Spin Off
* Partnership
* Merger or Acquisition
* Patent application
* Founding of a company
* Board term
* Invest
* Advise given
* Patent application
* Employment


When you search you get Entities back:

* Organization
* People
* Investment
* Patent (or invention)
* Media Mention

But here you could not show Investors, for example, because that's a Person or Company which is not mutually exclusive. If you did they could repeat.

On the  Network diagram you can see Entities.

* Organization
* People
* Investment
* Patent (or invention)
* Media Mention

And how they relate but you can't show People and investors. We can show Organizations by type in different colors

1. [Database Schema](https://github.com/SpinOffIntelligence/soiapp/wiki/Data-Scehma)