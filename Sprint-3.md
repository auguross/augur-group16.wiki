# Group 16 Sprint 3
# Austin Hales, Hamza & Yizhen

## Table of Contents
[Deployment Environment](#deploy-enviro)

[GitHub Issues](#github-issues)

[Added Files](#added-files)

[Edited Files](#edited-files)

[Developer Instructions](#dev-instruct)

[Project Expectations](#expected-project)



## <a name="deploy-enviro"></a>Deployment Environment
[Deployment Environment](http://ec2-18-217-141-58.us-east-2.compute.amazonaws.com:3333/)

## <a name="github-issues"></a>GitHub Issues
[GitHub Issues](https://github.com/computationalmystic/augur-group16/issues)

## <a name="added-files"></a>Added Files
- No new files were added

## <a name="edited-files"></a>Edited Files
augur/datasources/ghtorrent/ghtorrent.py
- Added SQL query that retrieves project information and languages for the selected project

frontend/app/AugurAPI.js
- Added endpoint to get project languages

augur/datasources/ghtorrent/routes.py
- Added metrics for project languages and information

frontend/app/components/NewForm.vue
- Added edit mode that displays information as text when not in edit mode, and displays information in html form when edit mode is enabled

frontend/app/styles/ghdata.styl
- Started adding css to information tab

frontend/public/app.css
- Started adding css to information tab

### Older Edited Files

[More Files](https://github.com/computationalmystic/augur-group16/blob/master/sprint4/newfile.txt)

## <a name="dev-instruct"></a>Developer Instructions
[Developer Instructions](https://github.com/computationalmystic/augur-group16/blob/master/Sprint3/developer-instructions.md)

## <a name="expected-project"></a>Expected Project to be delivered
By the end of the semester, our group plans on having three use cases complete. First, we have already implemented the ability to retrieve and display information and languages used by GitHub Projects. Second, we plan on creating a graph that will display the prevalence of each language by showing the amount of bytes for each. Finally, we have started the process of allowing the end user to edit the project information and have the database updated. Our first 2 use cases will almost certainly be completed on time, while the 3rd is still questionable. The frontend and backend for the 3rd use case is essentially complete, we are just having issues connecting the two.