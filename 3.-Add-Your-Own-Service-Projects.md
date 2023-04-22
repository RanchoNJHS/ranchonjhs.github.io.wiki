## add/remove service projects

- ask mrs. hartmann for credentials to the ranchonjhs gmail
- in the google drive folder named "Photos" (which the ranchonjhs gmail account has access to), create a new folder (with the naming convention of "<cosmetic name as it'll appear on the website> - <name of the html file/url>". Inside the folder, create a text file named desc.txt, which contains a short blurb in HTML format which will act as the description for the project
- upload images of the project into the same folder
- in the repository, open the projects folder. duplicate one of the existing html files and rename the file to correspond with what you named the google drive folder
  - inside the new html file, don't forget to change the title and description
  - change the link at the end of the google script execution link to the name of the html file (e.g. /exec?project=<Project Name Here>)
- done; the script automatically refreshes at like 2 in the morning, but if you happen to be impatient, go into the google script and run the function named refresh()

the service projects will automatically show up on the projects page and are sorted in alphabetical order