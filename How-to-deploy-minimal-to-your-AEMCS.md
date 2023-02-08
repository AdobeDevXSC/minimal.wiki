### Add a New Repo to AEM Program in Cloud Manager

1.	Click `Repositories` from Cloud Manager menu
2.	Click `Add Repository` from Repositories screen
3.	Enter `aemcs-minimal` as repository name, click `Save`

### Add Minimal Repo to New Repo

1.    Open `Terminal` if using MacOS

      Open `Command Prompt` if using Windows
      
      type
      ```
      git clone https://github.com/AdobeAEMXSC/minimal.git
      ```
2.	Switch folder, type
      ```
      cd minimal
      ```
3.    Obtain your Adobe org name from your Cloud Manager program URL.  `abc-xyz` is the Adobe org name in `@abc-xyz` from the following URL example
      ```
      https://experience.adobe.com/#/@abc-xyz/cloud-manager/repositories.html/program/1234
      ```
4.    Add a new remote `adobe` to new repo created in Cloud Manager, type the following in `Terminal` or `Command Prompt`

      :warning: NOTE: Replace `###YOUR-ADOBE-ORG-NAME###` with `your Adobe org name`
      
      ```
      git remote add adobe https://git.cloudmanager.adobe.com/###YOUR-ADOBE-ORG-NAME###/aemcs-minimal
      ```
5.    Push all the changes in remote `adobe` as the `main` branch in new repo created in AEM project in Cloud Manager, type the following in `Terminal` or `Command Prompt`
      ```
      git push adobe main:main
      ```

### Add Minimal Repo to Existing Repo

1.	Click `Repositories` from Cloud Manager menu
2.	Click `…` associated with `aemcs-minimal`, the click `Copy Repository URL`
3.	Open `Terminal` if using MacOS

      Open `Command Prompt` if using Windows
      
      type
      ```
      git clone [repository URL]
      ```
      * Example `git clone https://git.cloudmanager.adobe.com/myname/aemcs-minimal/`
4.	Switch folder, type
      ```
      cd aemcs-minimal
      ```
5.	Remove all files and directories, type
      ```
      git rm -rf .
      ```
6. Clean all unstaged files, type
   ```
   git clean -fxd
   ```
7. Commit all changes to git, type
   ```
   git commit -a -m "clean"
   ```
8. Get latest from minimal, type
   ```
   git clone https://github.com/AdobeAEMXSC/minimal.git
   ```
9. Copy latest from minimal
      * If MacOS, type
         ```
         cp -r minimal/* .
         cp minimal/.gitignore .
         cp minimal/.gitmodules .
         ```
      * If Windows, type
         ```
         xcopy /S /I /E minimal .
         ```
10. remove artifacts from minimal, type
      ```
      rm -rf minimal
      ```
11. add submodules, type
      ```
      rm -rf aem-dispatcher
      git submodule add --force https://github.com/AdobeAEMXSC/aem-dispatcher.git
      ```
12. Commit all new files to git, type
      ```
      git add --all
      ```
13. Commit all changes to git, type
      ```
      git commit -am "updated minimal"
      ```
14. push all commits back to New Repo, type
      ```
      git push
      ```