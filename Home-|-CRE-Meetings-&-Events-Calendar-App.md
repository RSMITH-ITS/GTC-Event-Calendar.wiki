# Overview
This solution is comprised of some SharePoint list customizations and Power Automate flows for reporting and notification. 
* [SharePoint Site | Corporate Real Estate] (https://alaskaair.sharepoint.com/sites/CorporateRealEstate/SitePages/Meetings%20and%20Events.aspx)
* [SharePoint List | GTC Meetings & Events](https://alaskaair.sharepoint.com/sites/CorporateRealEstate/Lists/GTC%20Events/AllItems.aspx)

## Power Automate Flows - Active
[Power Platform Solution](https://make.powerautomate.com/environments/Default-0f44c5d4-42b0-45c2-bf55-d0fea8430d33/solutions)
* **GTC Auditorium New Event Notification** - Sends email notification to events team members and a confirmation to the contact that completed the form. 
* **GTC Cal - Weekly Report Email - Scheduled** - creates a draft email report of upcoming 2-weeks of events for Kendra Breyer. This runs every Friday at 10AM. 
* **GTC Cal - Weekly Report Email** - this can be triggered manually from SharePoint list Quick steps. Let users select date range for the report, which is then generated in their DRAFTS folder in Outlook

## Power Automate Flows - Inactive
* **GTC Cal Event => Room Patio** this is a work-in-progress. Intent is that any new calendar requests where duration is 2hr+, it would automatically register with the Meetings & Events list


![Global Training Center - Auditorium](https://raw.githubusercontent.com/RSMITH-ITS/GTC-Event-Calendar/main/GTC-Auditorium03.jpg)
