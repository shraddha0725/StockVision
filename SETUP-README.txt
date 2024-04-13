SETUP INFORMATION:

i. How to run the program :

    You need to download the jar file and run the commands as listed in (ii) point.
    This will open the text based interface as seen in assignment 5. If you want to see the GUI,
    then a command line argument specifying "GUI" must be supplied along with the run command as
    follows:
    "java -jar pdp_assignment.jar GUI"


ii. JAR file - Setup and running

    1. The user can download the JAR file at any location, preferable in a folder that does not
    require administrator rights if possible, as it is less prone to run into errors during
    creation of folders or files while running the program.

    2. The user should have JAVA (with JDK 11) installed. Then, run the command
        "java -jar pdp_assignment.jar"
        in the command prompt or terminal, where "pdp_assignment.jar" is the .jar
        file provided to the user.

    3. Once this command is run, if there is no access issue to the file system of the operating
     system, then the code start working properly and the user can perform the desired operations
     by providing the required inputs to the program.

    4. Given we have tested for Windows mostly, if there is no Portfolio Folder created in your
     present working directory, create one before running the JAR. This is the place where your csv
     files will be downloaded, as well as the storage for your Portfolio and FlexiblePortfolio
     files.

v. Other important instructions and information

    1. Fractional amount of shares are now allowed.

    2. We are using AlphaVantage API (https://www.alphavantage.co) data in our program for fetching
    the stock prices for the list of provided stocks.

    3. Our code creates a folder named "Portfolios" where we store all the files required for the
    project, so that all the required files are only at one place. If the program is unable to
    create this folder due to access issues due to lack of administrator rights or similar issues,
    then the program will terminate at the start. If the user is using Windows, the following
    command on command prompt as administrator can be run to grant access to everyone so that the
    access issue will not occur:
        "icacls path_to_folder /grant:r Everyone:RX"
    where path_to_folder is the location where the .jar file is placed.

    4. In the folder "Portfolios", CSV files needed for the project will be placed by the code, and
    user can also create their own portfolios in a proper CSV format as defined in the next step
    and then load them into the program. Files that are in proper CSV format but at a random
    location in the computer cannot be loaded, as there could be permission issues for such files,
    and also it would be confusing for the user to load files from different locations as duplicate
    files may be created by the user at multiple locations if they forget where they created such
    files.

    5. Proper CSV format :
        - Should have the name of the file as "Portfolio_xyz.csv" or "FlexiblePortfolio_xyz.csv",
        where "xyz" should be alphanumeric only (a-z, A-Z, 0-9), and may contain spaces.
        Any other characters or filenames will not be accepted by our program to ensure
         that the user is loading the correct file and not a random file by mistake.
        - Should contain the desired number of columns only for different types of files (save a
        file and check the downloaded file for number of columns).        .
        - Should have the first row as header, with 3 column names as "Stock Name", "Stock Ticker
        Symbol" and "Number of Stocks".
        - Ensure that all the columns have data in the proper data format for the different types of
         portfolios.
        - We also have "Strategy_xyz.csv" for storing details about dollar-cost averaging
        strategies, but these cannot be loaded directly. They will be loaded along with the
        corresponding flexible portfolio file for that portfolio, both of them should be proper in
        order to load the strategy data properly.
        - Should not have any characters in the whole CSV which are not alphanumeric and which are
        not among the special characters in this list - [".", "*"].
        - The top row (header) of the CSV will be ignored by the code, so care should be taken that
        the top row does not contain any data that is required for the program.

    6. Any file that does not follow the rules mentioned in point (5) above cannot be loaded
    properly into the program.

    7. In the folder "Portfolios", we are also storing Stock data that we fetch from AlphaVantage,
    which is in the form of CSV files with the names of the files in the form of "Stocks_xyz_date
    .csv" where "xyz" is the ticker symbol for that stock, and date is the date on which the file
    was downloaded. The user should not modify or open these files, as it will cause issues while
    running the program. We also store the list of all stocks as a CSV file in the same folder.

    8. If the program is run after a few days, then the above file will be replaced with a file
    with the new date on which the program is run in its name, as we need the latest stock data
    available on that new date. This ensures that the stock data for the listed stocks is
    up-to-date, so that the user can also fetch the latest stock data and not just historic data
    that was downloaded a few days ago.

    9. The portfolios will be saved to the same folder "Portfolios" when user selects the option to
    save the portfolios, and they follow the proper CSV format mentioned above. They will be saved
    as CSV files with the file names as "Portfolio_xyz.csv" or "FlexiblePortfolio_xyz.csv", where
    "xyz" is the valid portfolio name provided by the user.

    10. We allow the user a fixed number of retries (currently 3) for few inputs, to input a correct
     value for various inputs like stock ticker symbol (should be from the list), portfolio name
     (should be unique), number of stocks (should be positive), valid date (as mentioned in point
     (ii) etc.
    These give the user a few chances to enter the proper values for such inputs, so that they
    do not have to repeat all the steps (like adding all the stocks again in case of writing an
    invalid stock ticker symbol for one or invalid portfolio name) just because of one invalid
    input.

    11. If the user fails to provide a unique name for the portfolio that is to be created newly,
    then the program will assign a unique ID for the portfolio after the maximum number of retries.
    The same thing happens when a user tries to load a portfolio with a name that a portfolio
    in the current list of portfolios already has, if the user does not add a unique name after the
     maximum number of retries.

    12. Currently, we are allowing creation of a new flexible portfolio that has a
    dollar-cost averaging strategy linked to it. The current requirement is this, but this feature
    can easily be extended to existing flexible portfolios too if required in the future.

    13. For dollar-cost averaging strategy, if a future date is given, or if the end date given is
    after yesterday, we generate transactions till yesterday as the stock market information for
    fetching the prices of the stocks in the portfolio are available only till yesterday. But this
    does not limit the strategy fulfillment for future dates, as the strategy details can be saved
    along with the portfolio details and then loaded on a future date and the new transactions that
    are part of the strategy (which may be missing earlier as they were run on an earlier date) will
     be shown now.
     Our program will ensure that all the transactions of the strategy up to the day the program is
     run on will be up-to-date, with the help of our persistence and transaction update logic.

     14. The GUI feature is available only for Flexible Portfolios as that is the current
     requirement.