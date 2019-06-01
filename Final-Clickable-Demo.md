##  Final Clickable Demo 
[Demo Webpage](https://annykong.github.io/uwcapstone-modeshift/)(https://annykong.github.io/uwcapstone-modeshift/)  |
[Demo GitHub Repo](https://github.com/AnnyKong/uwcapstone-modeshift)
<p float="left">
  <img src="https://github.com/AnnyKong/uwcapstone-modeshift/blob/master/images/page-1.png" width="140" />
  <img src="https://github.com/AnnyKong/uwcapstone-modeshift/blob/master/images/page-2.png" width="140" /> 
  <img src="https://github.com/AnnyKong/uwcapstone-modeshift/blob/master/images/page-3.png" width="140" />
  <img src="https://github.com/AnnyKong/uwcapstone-modeshift/blob/master/images/page-4.png" width="140" />
  <img src="https://github.com/AnnyKong/uwcapstone-modeshift/blob/master/images/page-5.png" width="140" /> 
  <img src="https://github.com/AnnyKong/uwcapstone-modeshift/blob/master/images/page-6.png" width="140" />  
<!--   <img src="https://github.com/AnnyKong/uwcapstone-modeshift/blob/master/images/page-7.png" width="130" /> -->
</p>

### Overview
Our solution is an interactive, mobile-friendly website which will be hosted on one of the transit agency’s servers. If an incident happens, the server will be activated and the website link will appear active on the official website of King County Metro (KCM), Washington State Department of Transportation (WSDOT), and Seattle Department of Transportation (SDOT), Sound Transit, as well as any other relevant transit agencies. The link would also be sent to Alert Seattle customers as well as those who subscribe to KCM, Sound Transit and WSDOT text alerts directing them to the website. 
#### System Design Overview
<img src="https://github.com/AnnyKong/uwcapstone-modeshift/blob/master/images/system-design.png" width="600" /> 

### Instructions to view on Desktop
- *Please use **mobile** for clickable demo, the Desktop version is only for demonstration of the Desktop design*.
- If you want to **view the Mobile version on Desktop**, please follow instructions below:
    - Make sure you are using **Chrome** browser
    - **Right click** on page and select **"Inspect"**
        - <img src="https://github.com/AnnyKong/uwcapstone-modeshift/blob/master/images/instruction-1.png" alt="insruction-1" width="350"/>
    - On **top right** of the page, click **"Toggle device toolbar"** to switch to the mobile version
        - <img src="https://github.com/AnnyKong/uwcapstone-modeshift/blob/master/images/instruction-2.png" alt="insruction-2" width="450"/>
    - On **top left** of the page, click on the red the area below, you may select any phone type you want
        - <img src="https://github.com/AnnyKong/uwcapstone-modeshift/blob/master/images/instruction-3.png" alt="insruction-3" width="350"/>
    - You are now ready to test the mobile version!
p.s. To go back to the Desktop version, just click on the "Toggle device toolbar" again
        - <img src="https://github.com/AnnyKong/uwcapstone-modeshift/blob/master/images/instruction-2.png" alt="insruction-2" width="450"/>


### Folder Structure
```
.                       // GitHub Repository contains all files for demo
├── css/                    // containing all css files for website styles.
│   ├── uwcapstone.webflow.css  // customized style file for this project
│   ├── normalize.css           // library style file 
│   └── webflow.css             // library style file made in webflow
│
├── images/                 // containning all logos and images used for this website.
│   └── ...
│
├── js/                     // containing all JavaScript files for dynamically updates the website.
│   ├── modeshift_live_traffic.js   // dynamically fetch and display live traffic data with GoogleMaps JavaScript API
│   ├── modeshift_map.js            // dynamically fetch and display routing recommendation with GoogleMaps ApIs
│   ├── modeshift_update.js         // dynamically mockup scenarios and button/tabs/search... funcationalities
│   ├── webflow.js                  // library js file made in webflow
│   └── vendor/                     // library files
│       ├── bootstrap.js
│       ├── modernizr-2.8.3-respond-1.4.2.min.js
│       ├── npm.js
│       └── jquery-1.11.2.min.js
│
├── index.html                  // main file including basic structure of our web
├── modeshift_live_traffic.html // map with incident demonstration and live traffic for "map section" ("map" tab)
├── modeshift_map.html          // map with routing recommendation for "routing section" (subpage under "plan your route" tab)
├── README.md                   // basic description of the project
└── .gitignore                  // files to ignore when commiting to this repository
```