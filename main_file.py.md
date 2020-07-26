**Milestone 3**: program implementations:
1. create DB or use an existing one according to command-line specifications.
2. In the DB, create and use tables using ORM (SQLAlchemy)
3. Get information about every web site using  API and commit it to the database.
3. Scraps a list of websites under the Stack Exchange websites
    (such as stack overflow, askUbuntu, etc)
4. Scraps several websites in a loop or concurrently by Multi-Process
5. Scraps the websites' individual User pages for the requested index. If the database entered by the user already existing in his SQL server, it will start the scrapping for each website from the last user scrapped. In case this is a new database, it will start from rank 1.
6. data for each user is transformed via generators:
    a. generator for a sequence of main pages (includes X individual instances in each page)
    b. a generator of instances of user object (includes a dictionary of the relevant data which was scrapped)
7. for each user, the scrapper receives the information and add it to the tables, checking integrity and duplicates.
8. When the user index reaches the user last index requested (according to the number of users to scrap)
    program breaks from the function (in the case of a loop, it will begin the next website. in the Multi-Process case,
    it can happen in en expected ratio - but it assures that each one of the websites will scrap all the requested users