milestone 2 summaries:
    the big change that has been done in this class is the removal of inheritance from dict methods.
    this change came because of 2 main reasons:

        1. the main purpose of inheritance dict methods was to save time and to be able to send the information
        in single instance without creating a new data structure.
        in these mile stone we realized that we don't need all the information about the user at once. thus we
        need to "slice and dice" user to different data sets. to do so we will have to keep a strict order in the code
        of the class variables.
        in our opinion this is very(!) risky and not worth the 1 ms that was saved in creating a new data set.
        memory wise - the data set id deleted after use so it's also negligible

        2. the second purpose of inheritance dict methods was to make sure that no one is changing the class variables.
        in a case of adding class variables after X users that were scrapped, a "hole" will be created in the data base
        and the X first users won't have the added info.
        because we'll be the only two programmers with excess to code, the fact that the data base is not in big scale
        and that we decided not to try and catch programmer error (just user error) - we decided not to
        inheritance dict methods.


    because we've changed the __init__ method to be shorter - all scraping info that is longer than one line
    will became a method of class user and will be called for.

    also, soup will become a user feature so other methods will be able to use it and we'll not need to create
    soup from main and send it to all the methods.

    user location will be determent by the geo-locator library. it receives the users location as written in the web
    converts it to  latitude and longitude then it will be called again to convert the  latitude and longitude to
    a global unique name of country and continent. using a dict that is located in the json file the continents name
    will be converted to a full name ('NA': 'North America').
    HOWEVER, between every request we need to set a sleep factor of 1 sec - thus every country takes more than 2 sec.
    ITS A LOT OF TIME.

    to solve this problem we've created a new table (Stack_Exchange_Location) that store the name of the country from
    the website and connect it ,by a one to many relationship, to the location table. now for every user we will first
    check for a match in the Stack_Exchange_Location table with his country in the website. match - the user will form
    a connection to the location in the Location table. no match - will use geo-locator.

    insert the user to the data base with SQLAlchemy using ORM.
    ORM lets us define tables and relationship using Python classes.
    also provides a system to query and manipulate the database using object-oriented code instead of writing SQL.

    to make as less commits as possible we've created a commit_list that collects all the new instance throughout
    the function and then adds and commits them at once.
    first we get the web site id from the data and check if the user location exists in the data base - if not will
    create a new Location instance.

    before creating any new instances, we must create a UserT instance and commit it to the data base. this way a
    user with a user.id will be created and we will be able to connect it to all other user information in the
    different instances.

    then we'll create an Reputation instance - will happen for every user.
    last but not least will be the tag instance - will check if Tag instance already exist - if not - will create
    new one. if exists would get that instance. then will form a connection between the Tags and a new User_Tags
    instance

    To avoid duplication of users in the database a unique set of ('name', 'rank', 'website_id') was declared.
    also, location, tags and website name was declared as unique.
    duo to the above - before every commit, an exception of IntegrityError will be raise to avid crash.
    in a case of duplication 2 actions will tack place:
    1. if the user was committed - the user will be deleted from the data base.
    2. the user url will be logged in the logger_not_scrapped to check what happened and scrape him latter if needed
     also a warning will be logged in the logger_user
