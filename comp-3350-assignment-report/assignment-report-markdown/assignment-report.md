# Assignment notes
#### Java version
When running `java --version` from my bash terminal, this is what I am using for my Java environment:
```
openjdk 17.0.21.1 2026-11-17
OpenJDK Runtime Environment (build 17.0.21.1+2)
OpenJDK 64-Bit Server VM (build 17.0.21.1+2, mixed mode, sharing)
```

#### IDE
Using IntelliJ IDEA 2026.2.3

Build #IU-262.10968.63, built on September 16, 2026

#### OS
Arch Linux

DE: Niri

Kernel Version: 6.18.65-1-lts

#### Github Fork
Link: https://github.com/migstoring/sudoku-desktop-game

## Getting the System Running (Field Notes + Reflection)

### Steps taken:
1. Used the found Maven script that IntelliJ has found upon opening the project.
2. Followed the `README.md` file, step 2. I built the project by executing the command `mvn install`.
    - Installed maven by executing `sudo pacman -S Maven`
3. After running `mvn install` I encountered a problem that my java version was off, I needed a jdk version of 21 or above.
    - Installed JDK version 21 by running `sudo pacman -S jdk21-openjdk` and then `sudo archlinux-java set java-21-openjdk`
4. In `/JdbcDao/pom.xml` under `project.build.plugins.plugin` for `jooq-codegen-maven`, I added a version tag under the `artifactId` and entered the following:
    - `<version>3.19.9</version>`
    - This is entered to match the codegen version in `/pom.xml` under project.dependencyManagement.dependencies.dependency.version for `jooq-codegen`
    - The build fails when doing `mvn install` because of this missing version tag
5. Upon running `mvn javafx:run -pl View`, the application runs with no issues.

### Build errors or dependency/configuration issues encountered:
1. When running `mvn install` for the first time, I encountered a problem in one of the jOOQ auto generated files in `/JdbcDao/target/generated-sources/jooq/sudokujdbc/jooq/generated/Keys.java`, where the `ForeignKeyRule` class wasn't found and the errors cascaded from there to the point that the `sudokujdbc` library cannot be found.

### Steps for diagnosis and resolving of issues
1. After running `mvn install` for the first time, the warning below shows up:
```
[WARNING] 
[WARNING] Some problems were encountered while building the effective model for sudoku.jdbcdao:JdbcDaoProject:jar:2.0-SNAPSHOT
[WARNING] 'build.plugins.plugin.version' for org.jooq:jooq-codegen-maven is missing. @ line 88, column 21
[WARNING] 
[WARNING] It is highly recommended to fix these problems because they threaten the stability of your build.
[WARNING] 
[WARNING] For this reason, future Maven versions might no longer support building such malformed projects.
[WARNING] 
```
2. This warning originates from `/JdbcDao/pom.xml`. The `build.plugins.plugin.version` tag is missing for `org.jooq:jooq-codegen-maven`
3. The solution for the warning is lining up the version of jOOQ used for both the code generator
4. The jOOQ codegen version can be found in `/pom.xml`. This is under the following tag: `project.dependencyManagement.dependency.version` for `org.jooq:jooq-codegen`. It has a version tag of `3.19.9`
5. Coming back to `JdbcDao/pom.xml`, I knew that this submodule uses jooq to interface with the database because of the warning. I added a version tag of `3.19.9` (the same version as the pom.xml in the root folder) for `org.jooq:jooq-codegen-maven`.
6. IntelliJ marked the change as an error at first. After entering `mvn install` in my terminal again, the whole project built with no issues.

### Overall Approach
- My approach was purely reading build files and build outputs when running `mvn install`
- I tried comparing build outputs from my terminal running the above command and IntelliJ's output window after pressing 'Run' when the `View/src/main/java/sudoku.view/App.java` file was opened
- IntelliJ didn't give a lot of useful info, so I mostly relied on the terminal outputs
- I was mainly fixated on the compilation error section of the build output and started my search there. The first error found is the following: 
    ```
    [ERROR] /home/miguel/Documents/local/school/fall-2026/comp-3350/assignment/sudoku-desktop-game/JdbcDao/target/generated-sources/jooq/sudokujdbc/jooq/generated/Keys.java:[12,25] cannot find symbol
      symbol:   class ForeignKeyRule
      location: class org.jooq.impl.QOM
    ```
- The amount of time I spent on searching in the `Keys.java` file didn't lead me anywhere so, I looked in other places in the build output until I found the warning mentioned in step 1 of "Steps for diagnosis and resolving of issues"

### Evidence
- The successful build logs has been dumped and will be included in the github fork
  - `/sudoku-desktop-game/comp-3350-assignment-report/evidence-successful-build-dump.txt`
- The photo below shows a screenshot of the end of the successful build logs
![Screenshot of the end of the successful build logs](evidence-successful-build.png)
- The photo below shows a screenshot of the application successfully running, it is the start-up screen
![Screenshot of the startup screen of the application](evidence-successful-run-startup.png)
- The photo below shows a screenshot of the application successfully running, it is the new game screen
![Screenshot of the new game screen of the application](evidence-successful-run-newgame.png)

## Understanding the System (In Your Own Words)

#### What problem does this (application) solve?
- This application runs and simulates a game of sudoku
- It solves a person's boredom and provides the user mental stimulation by solving puzzles
- For a person that commutes a lot or has time to wait, they can boot this application up to prevent a person from being bored

#### What are its major features?
- The game supports a range of difficulties to accommodate beginner sudoku players and the masters who wants challenge with their game
- It supports two languages: English and Polish, this can be important for any Polish users that are not very experienced with English
- The application supports two ways of saving a user's game progress
    - The user can save the game progress by writing a file and saving it to a location in the user's file system. They can then boot up the game at another time and continue their progress
    - The user can also save their progress via the application's internal SQLite database. This can be important for people that easily loses their save files in their file system. The game's progress is saved internally which prevents file clutter in a user's computer

#### How does a user interact with it?
- The user interacts with the application by running the commands found in the README.md file, specifically the following:
    - `cd sudoku-desktop-game` > `mvn install` > `mvn javafx:run -pl View`
    - This assumes the user has maven installed along with javafx
- The user interface is a window that requires the user to point, click and input the numbers in
- The saving and loading features of the app can be interacted with by clicking the save and load buttons

### Evidence for Name in UI
- The photo below shows the change I have made in line 25 of `View/src/main/resources/sudoku/view/SudokuGame.fxml`
![Screenshot of code changes in SudokuGame.fxml](evidence-nameinUI-code.png)
- The photo below shows the application reflecting the change I made. Note that this modification shows up when the 'New Game' button is clicked after startup.
![Screenshot of application reflecting the changes made](evidence-nameinUI-app.png)

## Architecture Exploration and Reflection
#### Describe the architectural style that appears to be present.
- This application uses MVC as its architectural style, but it lacks a controller submodule
- It is the case by looking at the project structure
    - View
    - Model
    - Dao, JdbcDao (acts as the Domain Specific Objects)
- The use of the MVC architecture is also mentioned in the project's README.md file

#### How are responsibilities divided across packages/classes?
- View
    - The View submodule is used to show all the UI related objects such as buttons, boxes, labels and their properties
    - This submodule also initializes the sudoku board, handles main menu logic and communicates with the data access objects (why can this not be in controller?)
- Model
    - This is where the main logic for the sudoku row, column, box and individual cells live
    - The logic that checks/verifies the number placement and solves the sudoku puzzle is also here
    - Initialization of sudoku board uses a listener design pattern
- DAO
    - Dao submodule
        - This module contains a factory that creates the `SudokuBoardDao` and `JdbcSudokuBoardDao` objects
        - The handling of reading and writing from and to a file is also located here (important for saving and loading the sudoku game progress)
        - The module keeps track of the already-created file names to load
    - JdbcDao submodule
        - Handles the initialization and communication with a SQLite database (important when saving game progress via internal database)
        - Has the appropriate handlers to read from a database, to write from the database and to handle the connection with the database

#### Is there separation between UI and logic? Provide examples.
- There is an apparent separation between the UI and the logic, there is the View and the Model submodules
- The view handles all the necessary UI elements such as labels, different kinds of buttons, boxes and images while the Model submodule doesn't handle any of these elements
- This does break when inspecting the `View` submodule closer, it has elements that would belong in a controller layer
    - An example is the `loadAvailableSudokuGamesFromDB()` method in MainMenuController.java. This takes info from the JdbcDao object directly and then uses the output to show to the user

#### Where is coupling high? Provide at least one specific example (class names + what depends on what).
- A class that has high coupling is the `GameController` class in the `View` submodule
- A lot of its logic relies on the `textField` object
- The textField object is a built in object from the JavaFX library 
- This textField object is used by the following methods in `GameController`
    - initSudokuBoardGridPane()
    - createTextField()
    - endGame()

#### Where is cohesion strong or weak? Provide at least one specific example.
The cohesion in the code base is strong, a lot of methods do what they're supposed to do and they do it well. An example I will provide is in `SudokuBoard.java` in the Model layer. All the getters here does what they are supposed to. As well as the helper and utility methods alongside the main getters. A spot where the cohesion becomes weaker is during the `setField()` method. It does the setting part well by getting the specific field and then setting its value but, this method also verifies the board right after. I think that the verifying part can be done in another method and keep the `setField()` method to be mainly for setting the field value.

#### Reflect on whether the architecture makes maintenance easier or harder. Support your claims with specific evidence from the codebase (file names, class names, call chains, screenshots, diagrams, etc.).
With the current codebase, it is not very easy to maintain due to the lack of a controller layer. The View layer does way more than it should by showing the UI elements to the user and also controlling the flow of the game via the `GameController` class. A new developer that is familiar with MVC will find it difficult to do an onboarding in this codebase as it doesn't fully follow MVC. The `GameController` and `MainMenuController` classes can go to a controller layer. As well as the verification parts of the `SudokuBoard` class in the Model layer, specifically the `isValidSudoku()` and `verifyBoard()` methods. This way, the controller can do all the work with regards to the game flow by calling the methods such as the `saveSudokuGame()`, `endGame` and `initSudokuBoardGridPane()`. The controller can also control the flow in the startup screen such as the handlers when the user wants to change the game language or to load a game via a database or file. In the other side, the controller can also set and verify inputs by calling Model specific methods like `setField()` then verify using `verifyBoard()`.

## Testing and Build State 

#### Are tests present in the repository?
Yes, tests do exist in the repository. All the modules has tests that loosely mimics the file structure of the source files, except for the View module. Not all classes are tested in Model, Dao, and JdbcDao modules but this is acceptable since a test file indirectly tests a source file. For example in the Model layer (/Model/src/main/java/sudoku/model/models), the classes `SudokuBox`, `SudokuColumn` and `SudokuRow` doesn't have their own specific tests but all these classes are used by `SudokuBoard`. This class uses the mentioned classes and is extensively tested via `SudokuBoardTest`. As for View, it plainly doesn't have a `test` directory and nothing in View is tested. This is a risk since no one has confidence that the code in view works as intended, if the View submodule only consisted of UI elements, the concern of not having tests would be smaller but, since View also has logic for the controller, which is also not tested, it is a big concern that no tests are being conducted in this submodule. Maintaining this submodule is difficult since if one part of the code doesn't work as intended, since there are no tests that calls out these bugs, it would be hard to trace the origin of the bug.

#### Testing
The photos below shows screenshots of the successful run of all the tests for each module. They do exist and none of the written test fails. As for coverage reports, I cannot give a percentage on how much code is being covered for tests. I do know that the View submodule has 0% coverage as none of its logic is tested at all. This implies that the UI code and controller code in View is prone to not working as intended, no one has confidence that it is working normally.

![Picture of all the tests passing in Model layer](evidence-test-running-model.png)

![Picture of all the tests passing in JdbcDao layer](evidence-test-running-jdbcdao.png)

![Picture of all the tests passing in Dao layer](evidence-test-running-dao.png)

### Adding my own test

#### What you chose to test and why.
I chose to test the `SudokuBoard.java` as it is the most important part of the codebase. The user would be interacting with this file a lot (given that it is an indirect interaction). I noticed that it has methods that aren't tested yet, ones that are metadata-related. I chose to test those methods to add on the test coverage.

#### Whether your test is a unit test or an integration test (and why).
The test I created is a unit test, the only concrete thing in the test is the sudoku board itself. This is also the only object that is being tested.

#### If refactoring was required to enable testability (describe what changed and why).
Refactoring was not required to make the class testable. There are other tests associated with the `SudokuBoard.java` file, I only added on to the tests. While no refactoring was required, I did uncover a bug in the logic, specifically the `setField()` and `getField()` methods.

The `setField()` and `getField()` methods work by taking in 'x' and 'y' parameters to access an individual 'cell' or 'field' in the board. Normally, we would get the `x'th` row and the `y'th` column but, in the implementation, we would get the `y'th` row and the `x'th` column. So, the get and set methods would read/write on completely different fields. For the `getField()` method, trying to do the fix would make the application enter an infinite loop so I kept the implementation as is but added a `TODO` beside it to mark the bug.

#### Where the test file lives in the project structure.
- Test file in: `/Dao/src/test/java/sudoku/dao/FileSudokuBoardDaoTest.java`
- Source file with bug in: `/Model/src/main/java/sudoku/model/models/SudokuBoard.java`

A picture below shows my added test and the evidence that it is passing.

![A screenshot of my new test.](evidence-own-test-code.png)


![A screenshot of my new test passing.](evidence-own-test-code-passing.png)

## Identifying a Maintenance Opportunity 
I have chosen a bug for this part of the report. I have uncovered a bug while trying to implement a unit test for `SudokuBoard.java`.

#### Describe the problem/change clearly
The problem is coming from the `getField()` and `setField()` methods in `SudokuBoard.java`. Both of these methods accepts an 'x' and 'y' value to fetch or write to a specific field (an individual cell on the board). The `rows` class member stores all the rows in the board, since the board has a hard-coded size of 9 rows and columns, `rows` will always have 9 entries, and within an entry, there are 9 inner entries.

The problem is that when we are accessing a row (for both `getField()` and `setField()`), we use the 'y' parameter to choose a specific one, and then we use the 'x' parameter to choose the specific `field` element within a row. The logic and use of the parameters is flipped. We should pick a specific row using the 'x' parameter and then choose a specific `field` element using the 'y' parameter. Screenshot of the uncovered bug found below.

![Picture of where the mentioned bug is located.](evidence-uncovered-bug.png)

Performing the change for `setField()` is necessary for the test I created in part 4 of this report to pass. I have also attempted to perform the fix for `getField()` but, doing so would result in an infinite recursive loop. The thread will repeatedly call `fillBoardRecursive()` in `BacktrackingSudokuSolver.java` and never exits. Evidence below.

![Evidence of an infinite recursive bug when performing the change.](evidence-infinite-recursive-bug.png)

#### Identify which classes/modules would be affected.
- The affected classes would be all the classes and methods that calls `getField()` and `setField()`. A list of classes given below:
    - JdbcDao
        - JdbcSudokuBoardDao
    - Model
        - BackTrackingSudokuSolver
    - View
        - DifficultyEnum
        - GameController

#### Explain architectural risk.
- All the classes and modules listed above would not work as intended. In order to have confidence that these classes and modules work, more tests has to be added to make sure that the methods and line coverages are close to 100%
- Since the bug came from a getter and setter of one of the few models of the codebase, these methods are used in multiple places in the codebase and so, performing the change requires hard-thinking on the impacts and long debugging sessions if a problem occurs
    - An example of a long debugging session due to the fix is the infinite recursion problem identified above 

## Overall Maintainability Assessment

#### Does the system appear actively maintained?
The system does not look like its being actively maintained. The last commit made was on June 23, 2024, which was almost two and a half years ago by the time of writing this (November 30, 2026).

#### Is technical debt visible? What evidence suggests that?
The repository has been archived by the owner and there are no issues opened that I could look at. Although, looking through the codebase, I found some things that could indicate technical debt, specifically in `SudokuBox.java` and in `SudokuBoardTest.java`. For `SudokuBox.java`, there's an `equals()` method that is commented out, it is a utility method that compares the elements of a sudoku box to another. Looking through `SudokuRow.java` and `SudokuColumn.java`, a similar `equals()` method does not exist. This could be a method that still has to be implemented.

As for `SudokuBoardTest.java` a helper method called `printBoard()` exist but also commented out. This implies that there is work to be done in this file. Either uncommenting the method to be used in one of the tests or remove it. Either way, work has to be done in this file which suggests that it is a technical debt.

There is a `TODO` comment in `DifficultyEnum.java` but no context about it is provided aside from the size of the board. The board size would not change the number of fields that are open for the user. This is technical debt since there is still work to be done. Either remove the `TODO` comment or expand on the board size feature. The developer could be planning to take different sizes for the board hard-coded as a 9x9 board, it could be 13x13, 19x19, etc. If this is the case, the constants `BOARD_SIZE` and `BOX_SIZE` has to change in `SudokuBoard.java` to depend on maybe another enum that selects the size of the board.

#### Are SOLID principles respected or violated? Provide examples.
Single Responsibility Principle:
- In the class-method level, SRP is mostly respected.
    - Where the principle is violated is during `setField()` in `SudokuBoard.java`. The field gets set (not properly due to a bug) and the method also verifies. The method that calls `setField()` should verify the placement also instead of `setField()` doing it automatically.
- In the submodule-class level, SRP is violated on one area.
    - The View submodule violates this principle since it has classes that should belong to the controller layer
        - The View is not only responsible to granular UI elements but also how it communicates to the Model and Dao layers directly

Open/Close Principle:
- This principle is respected for the most part. There exists switch statements but it is detached with the main logic. Examples below.
    - For the difficulty of the game, there is a switch statement that handles the amount of fields cleared depending on the difficulty. This is located in `DifficultyEnum.java`. If more difficulties are introduced, this file has to be changed to accomodate those difficulty addition. It is acceptable since this is the only file that needs to change and nowhere else.
    - For the language of the application, there are two switch statements that handles the language change. If more languages gets supported then these switch statements has to be expanded. Both statements are located in `LanguageEnum.java`, this is the only file that needs to be edited.

Lyskov Substitution Principle:
- This is respected. Best example to give is when the subclasses `SudokuColumn`, `SudokuBox` and `SudokuRow` extends `SudokuBaseContainer`. Each subclasses acts exactly as the parent class.

Interface Segregation Principle:
- This is respected. All classes only implements interfaces that are needed and appropriate. An example is the `Dao<T>` interface. The only classes that implements this are `JdbcSudokuBoardDao` and `FileSudokuBoardDao` which are appropriate since both are objects that interfaces with the SQLite database and a proprietary file created by the application respectively

Dependency Inversion Principle:
- This is not respected in some parts of the codebase. Example below:
    - The `JdbcDao` submodule depends on a SQLite database only. If in the future the app uses a different database, say MySQL, the following files has to change in terms of small difference between MySQL and SQLite such as dialect differences and ways of connecting to the database
        - `schema.sql`
        - `JdbcSudokuBoardDao.java`
        - `SchemaInitializer.java`

#### How difficult would it be to extend this system long-term.
Maintaining and extending this system long-term would serve its challenges. Most of the SOLID principles are respected and so debugging parts of the codebase could be easy. The application's architecture follows well-known design patterns such as Factory and Builder and architectural principles such as SOLID.

Where the challenges would arise is the loosely following of MVC. It has a Model and DAO submodules that are written well but, the View submodule "knows" too much. The View submodule handles all the granular UI elements that a normal View submodule should have but, it also handles game and application flow logic. If any of the buttons in the main menu or game windows are pressed, the View submodule will handle the logic. It does the calls to Model, Dao, or JdbcDao submodules directly instead of delegating the task to a controller submodule.

Another source of challenges comes from the lack of comments for each method in all submodules. While adding a Javadoc comment for each method isn't required, especially for very simple methods such as a get and set, it would increase the overall readability of the codebase.

Overall, since the codebase tries to follow MVC, common design patterns such as builder, listener and factory, and complies to architectural principles such as SOLID. It is quite easy to be familiar with the code.

#### Would you recommend incremental improvement or a major refactor? Why?
I would recommend a major refactor of the View submodule. The logic that handles game and application flow should be delegated to a Controller submodule for better readability and to follow the MVC architecture more.

As for everything else such as bug fixes, feature expansions like wider difficulty and language support, or documentations, keeping an incremental improvement approach would be benificial. No major refactoring needed as the majority of the codebase is well written.
