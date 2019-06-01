
[Demo Webpage](https://annykong.github.io/uwcapstone-modeshift/)(https://annykong.github.io/uwcapstone-modeshift/)  |
[Demo GitHub Repo](https://github.com/AnnyKong/uwcapstone-modeshift)
## Overview
Our solution is an interactive, mobile-friendly website which will be hosted on one of the transit agency’s servers. If an incident happens, the server will be activated and the website link will appear active on the official website of King County Metro (KCM), Washington State Department of Transportation (WSDOT), and Seattle Department of Transportation (SDOT), Sound Transit, as well as any other relevant transit agencies. The link would also be sent to Alert Seattle customers as well as those who subscribe to KCM, Sound Transit and WSDOT text alerts directing them to the website. 

<p float="left">
  <img src="https://github.com/AnnyKong/uwcapstone-modeshift/blob/master/images/page-1.png" width="130" />
  <img src="https://github.com/AnnyKong/uwcapstone-modeshift/blob/master/images/page-2.png" width="130" /> 
  <img src="https://github.com/AnnyKong/uwcapstone-modeshift/blob/master/images/page-3.png" width="130" />
  <img src="https://github.com/AnnyKong/uwcapstone-modeshift/blob/master/images/page-4.png" width="130" />
  <img src="https://github.com/AnnyKong/uwcapstone-modeshift/blob/master/images/page-5.png" width="130" /> 
  <img src="https://github.com/AnnyKong/uwcapstone-modeshift/blob/master/images/page-6.png" width="130" />  
  <img src="https://github.com/AnnyKong/uwcapstone-modeshift/blob/master/images/page-7.png" width="130" />
</p>

## System Design Overview
<img src="https://github.com/AnnyKong/uwcapstone-modeshift/blob/master/images/system-design.png" width="600" /> 

### Notification System
Text notifications will be available for signup and used primarily to provide updates for the current incident, but the user will also be able to sign up for future incident notifications and regular transit updates through the same service.
1. Subscribe to the current incident for 24-hour updates
1. Subscribe to the future incident notifications via AlertSeattle
1. Sends live incident update with inputs from VCC
1. Display a live traffic map to show the affected routes with visualizations (e.g. red for heavy delay, white for no delay)

### Recommendation System
Inputs for route recommendations will be fetched from the VCC and will be displayed as options for the most time-efficient route and one that prioritizes the use of transit. The following is a list of options we provide and where we find most helpful to find transportation information in the current market. If technologically possible, we recommend that a live map with incident information (via VCC information) be displayed on our website. However, due to potentially heavy web traffic, we are concerned that the host server will be overloaded and the website will be affected and crash. Thus our initial solution prioritizes redirecting the user to other platforms with specific solutions to split the server traffic.
1. Public transit - redirects to Google Maps or OneBusAway
1. Bikeshare - redirects to Migo app
1. Walk - redirects to Google Maps
1. Rideshare - redirects to Uber, Lyft, or Via
1. Drive - redirects to Google Maps

### Parking System
Our solution would provide parking extensions and personalized recommendations to support the general population in shifting transportation modes. In the case of a major accident that causes a delay upwards of three hours, we recommend that SDOT provide 12- or 24-hour free parking in the affected area. Moreover, we advise public sector agencies to collaborate with large private sector employers (e.g. Amazon, Microsoft) to provide 24-hour free parking to their employees.
1. Extend parking time and provide easily accessible online validation (such as through the PayByPhone app)
1. Locate street parking - redirect to PayByPhone app
1. Locate private parking lot - redirect to SpotHero website

### Ticketing System
Provide mobile ticketing options to support mode shift from SOV as well as first-time users who are unfamiliar with the local public transit system and/or do not have an ORCA card. 
1. KCM allows the user to use public transit free of charge.
1. Solution guides the user to the online or physical ticket purchase location.

### Assumptions
Based on the previous claims, we will assume the following will be available for our solution:

1. Live traffic map from one of the following three options:  
  1.1 VCC will provide a real-time traffic update map  
  1.2 KCM will develop a live traffic map based on the VCC’s real-time information    
  1.3 Google Maps will update its map to keep track of real-time traffic congestion    
1. VCC will provide text-based or machine-readable live incident updates   
2.1. Time estimation of delays  
2.2. Bus reroute  
2.3. Lane and road closures  
1. SDOT and large-scale employers will provide free parking for affected areas
1. SDOT will develop a relationship with the PayByPhone App to allow extended parking
1. Incident notification will be spread through social media, local news (online and TV), radio, text alerts, and electronic road signs
