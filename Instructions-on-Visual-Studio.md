##Linking Visual Studio to Org
#### 1. Clone the GitHub repo to your local machine
#### 2. Open that folder in Visual Studio Code
#### 3. Open config/project-scratch.def.json
#### 4. change "orgName": "WHATEVER IS HERE" to "orgName": "THE NAME OF YOUR PLAYGROUND ORG"
#### 5. SFDX: Authorize Org (THIS SHOULD BE YOUR ORG THAT YOU AUTHORIZE).
#### 6. You should then be connected to your org and can now make any changes to it as you see fit.


## To Pull from the Org
#### 1. Customize manifest/package.xml
#### 2. Add another <types> <members>*</members <name>CUSTOMOBJECTNAME</name> </types>
#### * ^This will tell the org what object information to pull to your visual studio code project^
#### 3. Right click the force-app folder and towards the bottom it should say something along the lines of SFDX: Request from Org. This should pull everything that you've requested and that's in the package.xml file to your local project.

## To push to the Org
#### 1. Right click the file or folder you want to push to the Org
#### 2. Towards the bottom of the drop-down menu it should should SFDX: Push to Org or something along those lines
#### 3. You should be done.

