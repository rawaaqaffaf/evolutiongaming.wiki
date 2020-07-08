## Task Description

This is a task to automate the below test cases on www.ss.com/en, which is a portal of private ads. 

### What to test?
* Adding ad to memo as a favorite. Go to any category, search for an ad, open it, scroll down to see "Add to favorites"
* Once you click it, it gets added to the "Memo" section of the site (you can go to the memo section by clicking on a memo button at the top in the header menu).
* Alternatively, you can select ads from the list and add several to Memo at once. You can do that while searching as well - the advanced search from the header menu. 

### Frameworks and automation tools used:
* I used the selenium web driver for browser automation.
* The scenarios and logic were implemented with nodeJS.
* This test is written with node JS, tests are done by the unit testing framework.
* For specs and test cases description I used cucumber to write BDD test cases.
* For full integration between selenium, cucumber, and nodeJS, [selenium-cucumber-js](https://www.npmjs.com/package/selenium-cucumber-js#helpers), which is a JavaScript browser automation framework.

Comments are added inside lines of code for full details on functions.

Elements are mostly located via xpath, ids and tagnames.

## Project Design:
The project is divided into 5 folders:
1. Features: Where I listed all the features files written in gherkin
1. Page-Objects:
1. reports:
1. step-definitions:


## Cases covered:
1. Searching for an ad.
2. Searching for an ad using the advanced search.
3. Adding an ad to the memo page via the ad page itself.
4. Adding multiple ads to the memo via the add to fav option on the search results page.

## Requirements :
1. Install the repository on your folder.
2. Open the command line and change directory to the location where you installed the repo.
3. Run the search-related test cases by typing this command : `node ./node_modules/selenium-cucumber-js -s ./step-definitions/search.js -b firefox`
4. Run the ad to memo test cases by typing this command: `node ./node_modules/selenium-cucumber-js -s ./step-definitions/search.js -b firefox`
