For Autolab website, its complete revamp to satisfy the following goals:

1. Reduce website loading requirements    
    Right now, Autolab page is about 4.5MB; for the functionality we are offering, we should be able reduce the download size to under 300KB.
1. Have the submit page form cache past entries so that students do not have to fill the form again and again
1. Replace material with material design lite
1. Cache the site content so that there is no repetitive download of content for each page refresh
1. Redo the client-side JS to satisfy the following scenarios.
    1. Make one socket.io request per evaluation
    1. Improve the code quality of all the application-specific JS
1. While doing the coding, maintain top code quality with no issues (as checked by codeclimate)

In summary, work would be limited to replacing / changing content in public directory with minor tweaks to main_server.js to send across zipped content to browsers.