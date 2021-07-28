## Linking Visual Studio to Org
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
#### 3. Right click the force-app folder and towards the bottom it should say SFDX: Retrieve Source from Org. This should pull everything that you've requested and that's in the package.xml file to your local project.

## To push to the Org
#### 1. Right click the file or folder you want to push to the Org
#### 2. Towards the bottom of the drop-down menu it should say SFDX: Deploy Source to Org
#### 3. You should be done.

## Pull Changes from Main to your Branch
#### 1. Click "Pull Request" on the Repo tabs
#### 2. Click "New Pull Request"
#### 3. The "base: BRANCHNAME" is the branch you want to change and "compare: BRANCHNAME" is the branch you want the changes to come from.
#### 4. Ensure the changes displayed are what you want, then click "Create Pull Request"
#### 5. Enter information regarding the change. No matter how small it is, you want to be as detailed with the changes in order to showcase changes.
#### 6. Click "Create Pull Request"
#### 7. Make sure there are no conflicts with the base branch
#### * If there are conflicts make sure that you don't override anything that would be a problem. If the commits would create a problem with your personal files don't override it. 
#### 8. Click "Merge Pull Request"
#### 9. If you want to you can delete your branch or you can leave it
#### 10. Close the Pull Request
#### 11. On Visual Studio Code git pull on that branch to update it. If you have any changes you want to push to the org make sure they are committed first. If you don't need to commit any changes then just pull.
