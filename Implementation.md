# Setup Requirements

Prepare a ZIP folder containing the submissions to be graded with an accessible file path  (e.g., C:\Users\Admin\Desktop\submissions.zip).

***


# How to Run

* Locate the App.class file in the source directory.

* Run the main method in App.class.

The program will start and prompt the user to input the address path of the ZIP folder containing the submissions.
Example:

### C:\Users\Admin\Desktop\submissions.zip


* Once the path is provided, the program performs the following steps automatically:

> Extract files from the ZIP folder.

> Evaluate each class in the submissions.

> Calculate scores for the submissions.

> Generate a report for each submission.


### Output Location:

The report will be saved in the respective student submission folder

### Interface Details

The application runs on a command-line interface (CLI).

***


# Important Notes: 

This is not a GUI-based program; all interactions are via text prompts in the terminal or command prompt.

Due to a **bug** with not detecting the classpaths at runtime, you MUST run the app and AGAIN enter the address of the zipped folder without deleting extractedSubmissions from the working directory.