[Home](#) | [Internet](#) | [Intranet](#) | [.NET / JAVA templates](#) | [Changelog](#)

CDTS: Centrally Deployed Templates Solution, IITB Branch Award: Excellence in Transforming our Business/Operations, GTEC: Distinction Awards

> CDTS v4.0.32 has been released. Any issues can be reported to nc-sgdc-cdts-gd@hrsdc-rhdcc.gc.ca. Please note that the next release of the CDTS is scheduled for April 2020.

# What is the Centrally Deployed Templates Solution (CDTS)?

The purpose of the CDTS is essentially to deliver the presentation layer of the Canada.ca theme or Intranet.canada.ca theme to web assets. It decouples the presentation layer from the business logic of a static website or web application and allows rapid updates across multiple networks.

The CDTS will help you meet the target option on the maturity model presented by Treasury Board Secretariat (TBS) for the Web Renewal Initiative (WRI). Easily implement the following:

* Keep pace with the frequency of Canada.ca updates; 
  * Implement updates within the required narrow timeframes;
  * Reduce ongoing development and maintenance costs;
  * Ensure Canada.ca requirements are implemented consistently;
  * Enable centralized management of the presentation layer of all web assets by December 31st 2017 with centrally deployed templates.
* Aligned to Government of Canada (GoC) WRI
* Aligned to Canada.ca Look and Feel (Information Architecture standard)
* Includes “versioning” process for Web Experience Toolkit (WET) updates

More information about the CDTS is available on the CDTS history page.

# Which CDTS version is right for me?

Before you go through the decision tree, please register for the CDTS. It's important you register so that you receive any announcements concerning the CDTS! In the decision tree below, the following questions will be asked:

* What theme will you use? Simple question, do you want to use the GCWeb theme which is the Canada.ca look and feel or the GCIntranet theme which is the Intranet.canada.ca look and feel. Typically a public facing web asset will use the GCWeb theme and any intranet site will use the GCIntranet theme.
* Do you require a versioning system? The versioning system question requires you to decide how you want to receive updates from the WET. If you answer yes this means you will NOT automatically receive any new WET updates. You will implement a "version" in your web asset and add a mechanism to keep this updated as you do your testing for each new WET version. If you answer no this means that you will automatically receive all new WET releases with no intervertion on your part using the "run" version. 
  * Please note that whichever decision you make you will ALWAYS receive updates to the GCWeb theme related to the mega menu. Any common changes to the header/footer will be automatically pushed to your web asset. You need to have implemented the latest or two previous versions of the CDTS to obtain updates.
* Will you need a custom header/footer? For this question you will need to decide if you need a custom header/footer. Keep in mind this is different than removing or adding certain elements that are allowed as per the C&IA specifications document. Any element that can be implemented using the C&IA specifications document does not require a custom header/footer and is available in the default version of the CDTS. Currently it is advisable to not implement a custom header/footer unless you have permission to do so from your department, TBS or Principal Publisher.

![CDTS version selection decision tree.](https://cenw-wscoe.github.io/sgdc-cdts/img/CDTS-Flow-Chart-En.png)

Please see below for the results of your decision tree. We suggest you consult the main implementation pages (GCWeb / GCIntranet) first, the links below will guide you to the quick implementation checklists.

1. GCWeb / version - Application - Target: You want to implement the Canada.ca theme with a custom header/footer and you want to test any new changes that are released.
2. GCWeb / version - Default - Target: You want to implement the Canada.ca theme with the default header/footer and you want to test any new changes that are released.
3. GCWeb / run - Application - Target: You want to implement the Canada.ca theme with a custom header/footer and you want to always be up to date with the latest WET and Canada.ca changes.
4. GCWeb / run - Default - Target: You want to implement the Canada.ca theme with the default header/footer and you want to always be up to date with the latest WET and Canada.ca changes.
5. GCIntranet / run - Default - Target: You want to implement the Intranet.canada.ca theme with the default header/footer and you want to always be up to date with the latest WET and intranet.canada.ca changes.
6. GCIntranet / run - Application - Target: You want to implement the Intranet.canada.ca theme with a custom header/footer and you want to always be up to date with the latest WET and intranet.canada.ca changes.
7. GCintranet / version - Default - Target: You want to implement the intranet.canada.ca theme with the default header/footer and you want to test any new changes that are released.
8. GCIntranet / version - Application - Target: You want to implement the intranet.canada.ca with the custom header/footer and you want to test any new changes that are released.
