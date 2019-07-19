Pre-requisites:
* SFDX: https://developer.salesforce.com/tools/sfdxcli
* Node.js/npm (Current): https://nodejs.org/en/
* Git: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git (If you're on Mac OS, just type `git` in terminal and it will ask you if you want to install XCode)
* Sourcetree: https://www.sourcetreeapp.com/

IDE:
* Visual studio code: https://code.visualstudio.com/
* SFDX plugin: https://marketplace.visualstudio.com/items?itemName=salesforce.salesforcedx-vscode

Setup:
1. Log into Github
2. Click your profile (upper right) and go to Settings > Developer Settings > Personal Access Tokens > Generate New Token
3. Create the new token, check all the boxes available and label the token to describe your Machine
4. Once created, copy the token and save it (you will need it later for authenticating through terminal)
5. Create a Workspace folder on your local machine
6. Open your terminal and navigate to your Workspace folder
7. Run git init <br>
    a. This makes this folder available to use git
8. Clone the SFDC repo into whatever workspace folder you want: `git clone https://github.com/sproutsocial/SFDC` <br>
    a. You will be prompted for Username and Password <br>
    b. Username is your github username <br>
    c. Password is that Security Token you saved from step 4 <br>
9. Navigate to your new SFDC folder <br>
    a. This folder was created from the clone <br>
10. Run `npm install`
11. Authenticate with your production ("Dev Hub") credentials: `sfdx force:auth:web:login --setdefaultdevhubusername --setalias production` <br>
    a. This makes a connection to our production org, in case you have to push packages
12. Authenticate with your sandbox environments credentials: `sfdx force:auth:web:login --instanceurl https://test.salesforce.com --setalias sandbox-environment-alias`<br>
    a. The two main ones are staging and test <br>
    b. If you have any other developer sandboxes you would like to connect to, use this same method <br>
13. Create a [scratch org](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_scratch_orgs.htm) for development using the create-scratch-org.js script located in the build directory. There is an npm script in our package.json which can be used to easily run this script: `npm run createOrg`
14. Once you make any changes to your code, you can then push those changes to your scratch org by running `npm run build`. The build script runs `sfdx force:source:push -u development`.
15. Finally, once your org is created and your source has been pushed, you can open it by running `npm run dev`

Once the build script completes you're ready to begin development. See the package, development lifecycle, testing, and code review pages for more info.