Text Description of the Design:

Design Changes made - Justification:

CONTROLLER :

- Created a new GUI Controller, which acts as a medium between model and GUI view.
- This new Controller is now created at first without the view, then the view object
is supplied to it. This ensures that we attach the controller to view as a
listener on the Actions on various GUIs.
- The previous Controller is now triggered from Main in a different way, and it supports the
earlier text-based version of the program.

MODEL :

- Implemented the new operations in Flexible Portfolio extends these to
support the strategy creation as well as investing weighted stocks.
- These two behaviors are part of a new Interface, which is extended now by the
previous model, FlexiblePortfolio. We did this to not violate the Interface Segregation Principle
and because the new features are applicable to the Flexible Portfolios.
- Extracted the reading and writing of file logic to a new interface IPersistablePortfolio.

VIEW:

- Added a new View that is responsible for GUI creation.
- The new view now takes in the GUI controller object, which acts as a listener to the function
calls when buttons are clicked on the View.
- The user has the option to switch between the text-based and GUI versions of the View,based on the
 Command Line Arguments they supply when running the jar file.

---------------------------------------------------------------------------------------------------

CONTROLLER :

1. Abstraction of common code - few functionalities which were common for both portfolio
and flexible portfolio have been put in one place
2. New controller which starts the previous one - Code reuse from previous controller
without modifying any logic in it.
3. New Interface for public methods of last time - Both FlexibleController and Controller
share start() as common, so to extend both, removed functions for create/getValue/getDetails into
seperate interface.


MODEL :

1. Followed the same approach - Inner POJO classes which have outer facing classes i.e. We have
PortfolioBuilderImpl which creates the Portfolio objects for controller, and added new
FlexiblePortfolio, which creates the Portfolio objects for new FlexibleController
2. CSV GetDataFromAPI logic extracted because feedback was that you can have any API provider -
extracted it into its own interface and implementation.
3. StockTrends created which is responsible for creating statistics information.
4. BarPlotBuilder created which is responsible for interacting with GetDataFromAPI to produce plots

VIEW:

1. No change made to existing IView, instead new display Menus part of IFlexibleView. The
FlexibleView also contains logic of the startup menu for toggling between the portfolios.


---------------------------------------------------------------------------------------------------

Our design is still based on the MVC model. We have one view, one controller and 2 classes sharing
the model logic.

The main method of this project instantiates our view and model. These objects are passed to
 controller so that it can delegate the operations as
per input provided by the user.

VIEW:

1. The IFlexibleView interface contains the method signatures exposed to the FlexibleController.
2. We have the displayMainMenu/displayFlexibleControllerMenu, as well as the old displayMenu feature
which is used to render the Text-based menu to the user.
3. There are 3 menus - the main menu, which can be used to toggle between menus and the
conceptual/virtual portfolio creator as well as the flexible portfolio creator.

MODEL:

1. We have tried to represent FlexiblePortfolio entities as extension of the Portfolio i.e.
FlexiblePortfolio is-a Portfolio with a new Transactions map.
2. To add some stocks at start, we have integrated the API from AlphaVantage to get all stocks,
which get added initially when user is shown the portfolio creator menu.
3. We have the StockBuilder class which is used to create Stocks in the System.
4. The logic of getting Data from API has been extracted into the IGetDataFromAPI interface and its
GetDataFromAlphaVantageAPI implementation. In future, any other integration of API will be smooth
given we have used the parent type.
5. We have the BarPlotBuilder class which is used to generate data about plots working with the
GetDataAPI.
6. We also have created the StockTrends class which takes care of the statistics features on stocks.
7. There are multiple enums created as well as smaller classes which inject into other classes. Eg.
Action Enum is used in Transaction class, which is inturn injected into the FlexiblePortfolio model.

CONTROLLER:

1. Responsible for taking the user input.
2. Calls the view to render the startup menu as and when required.
3. On the basis of input provided, it will decide which method to call.
4. Calls the model methods for the actual business logic, only responsible for validation, and
delegation.
5. The user can terminate the program by entering specific input when prompted.
6. Toggles between the portfolio list based on the type of object which calls the function.
