
- [ ] This course repository is set to `public`.
&nbsp;
- [ ] GitHub pages is turned on.
  - [ ] Go to `Settings` > `Pages`. Underneath `Source`, choose `main` for the branch and select the `docs` folder. Then click `Save`.  
  - [ ] Check `Enforce HTTPS`.
  - [ ] On the home page for the repo, add the URL to the repository details (Gear icon next to "About").
    - [ ] The URL should look like "https://genomicseducation.org/REPO-NAME".
    - [ ] The "About" shoud look like "Genomics Education Module: {Short Name}"
    - [ ] Tag "genomics", "education", "entry level", and then any other relevant tags (check the Module table on the home page for ideas!)
&nbsp;
- [ ] [Set branch protections settings](https://www.ottrproject.org/getting_started.html#8_Set_up_branch_rules).
  - [ ] `main` branch has been set up:
    - [ ] `Require pull request reviews before merging` box is checked.
    - [ ] `Require status checks to pass before merging` box is checked.
      - [ ] Underneath that `Require branches to be up to date before merging` box is checked.
  - [ ] Add `jhudsl-robot` to the "Bypass list" at the top of the page, so it can run some of the workflows without a pull request. Click "+ Add bypass" and start typing the name to add. 
  - [ ] Click `Save` at the bottom of the page!
&nbsp;
- [ ] Google Analytics is set up.
  - [ ] With the Hutch DaSL Gmail, log in to https://analytics.google.com/ and create a new property code
  - [ ] In the `_quarto.yml` file, replace "XXX" with the property code
