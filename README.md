# Kakuro

A web version of the Kakuro number puzzle, built with ASP.NET Web Forms on .NET Framework 4.8 and backed by a SQL Server LocalDB database.

In Kakuro, each white cell takes a digit from 1 to 9. Each clue gives the sum of the run of cells to its right or below it, and a run can't repeat a digit.

## Team

- [@ALPHVMANE](https://github.com/ALPHVMANE)
- [@Chadi-F](https://github.com/Chadi-F)
- [@Jeffrey55661](https://github.com/Jeffrey55661)

## Features

- **Accounts:** register, log in and view your profile.
- **Levels:** play saved puzzles. Your progress is saved cell by cell, so you can come back to a puzzle later.
- **Random boards:** generate a new puzzle by board size and difficulty.
- **Custom boards:** lay out your own puzzle grid and play it.
- **Leaderboard and history:** see top scores and your past games.

## Project layout

```
Kakuro.sln
Kakuro/                  Web application
  Model/                 Game logic and data access
    Board.cs, Cell.cs      Board and cell types (Clue, Entry, Empty)
    BoardService.cs        Builds boards for the pages
    PuzzleManager.cs       Loads saved, random and custom puzzles
    RNGController.cs       Random puzzle generation
    SQLManager.cs          Database queries
    User.cs                User account model
  Views/                 Pages (Login, Register, Levels, Gameplay,
                         BoardGenerator, Leaderboard, History, Profile, ...)
  Content/               Stylesheets (site CSS and Bootstrap)
  Scripts/               JavaScript libraries
  App_Start/             Routing and bundling setup
  Web.config             Settings, including the database connection
UnitTesting/             Unit tests
```

## Requirements

- Windows
- Visual Studio 2022 with the **ASP.NET and web development** workload, or JetBrains Rider
- .NET Framework 4.8 developer pack
- SQL Server Express LocalDB, which is included with Visual Studio

## Getting started

1. Clone the repository and open `Kakuro.sln`.
2. Restore NuGet packages. Visual Studio does this when you build. You can also right-click the solution and choose **Restore NuGet Packages**.
3. Set up the database (see below).
4. Set `Kakuro` as the startup project and press **F5** to run it in IIS Express.

## Database

The app connects to `Kakuro/App_Data/Kakuro.mdf` through LocalDB. The connection string is in `Kakuro/Web.config`:

```
Data Source=(LocalDB)\MSSQLLocalDB;AttachDbFilename=|DataDirectory|\Kakuro.mdf;Integrated Security=True
```

`App_Data/` is ignored by git, so the database file isn't in this repository. To run the app, copy `Kakuro.mdf` into `Kakuro/App_Data/`, or create a new database there with these tables:

| Table       | Holds                                                    |
|-------------|----------------------------------------------------------|
| `Users`     | Accounts and how many levels each user has completed     |
| `Board`     | Puzzles: size, difficulty and score                      |
| `Cells`     | The cells of each puzzle, with clues and correct values  |
| `GameState` | One play session per user and board, with its status     |
| `CellState` | The values a user has entered during a session           |

## Running tests

The tests are in `UnitTesting/UnitTest1.cs`. Open **Test Explorer** in Visual Studio (**Test > Test Explorer**) and choose **Run All**.
