milestone 1 + 2: program implementations:
1. create DB or use an existing one according to command line specifications.
2. In the DB, create and use tables using ORM (SQLAlchemy)
3. Scraps a list of websites under the Stack Exchange websites
    (such as stack overflow, askUbuntu, etc)
4. Scraps several websites in a loop or concurrently by Multi Process
5. Scraps the websites' individual User pages for requested index (not necessarily from the beginning)
     until the number of sequence(s) requested. The default argument will be 'auto-scrap' that starts to scrap from the
     last user in the data base - per website.
6. data for each user is transformed via generators:
    a. generator for sequence of main pages (includes X individual instances in each page)
    b. generator of instances of user object (includes a dictionary of the relevant data which was scrapped)
7. for each user, the scrapper receives the information and add it to the tables, checking integrity and duplicates.
8. When the user index reaches the user last index requested (according to the amount of users to scrap)
    program breaks from the function (in the case of a loop, it will begin the next website. in the Multi Process case,
    it can happen in en expected ratio - but it assures that each one of the websites will scrap all the requested users
Along with the main file, the program include the following files:
1. command_args - file which arrange the user input from the command line
2. logger - file contains class logger - for general logger format
3. ORM - file that defines schema using ORM - create tables and all relationships between the tables in the database.
4. working_with_database - file that contains most of the function which CRUD with the database
5. website - includes the class Website(object) - create soup of pages, find last page and create soups for main topic pages
6. user_analysis- includes the class UserAnalysis(Website) - create a generator of links for each individual user page
7. user- includes the class User(Website) - extracts the data in the individual user file and add the data to the
relevant tables
8. mining_constants.json - json format file contains the constants for all the program.
                               each file imports the data that is relevant to run the file.
9. requirements.txt - file with all the packages and dependencies of the project