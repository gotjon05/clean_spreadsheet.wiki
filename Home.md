# Goal of this program: I want the create Excel buttons, Load, Transfer and Clear. Where Load executes a python script that cleans the excel spreadsheet. 


## Writing the Script
**How to read dataset from local computer file  **
Solution: Had to add 'r' next to the file path to convert normal string to raw string
ex. df = pd.read_csv(r"C:\Users\nandika\Desktop\homeprices.csv")
https://github.com/jupyter/notebook/issues/3805
https://realpython.com/python-data-cleaning-numpy-pandas/

##Excel Side \newline

**How to execute python script from Excel via VBA. User will click buttons that execute python script. **
https://docs.xlwings.org/en/stable/vba.html

Accessing VBA \newline


shortcut = Alt + F11
https://www.youtube.com/watch?v=JLQ8OuW0FlY

**Creating visual basic button **


https://www.youtube.com/watch?v=dmdolFcS-fI