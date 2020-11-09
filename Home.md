# Goal of this program: I want the create Excel buttons, Load, Transfer and Clear. Where Load executes a python script that cleans the excel spreadsheet. 
An alternative solution to How to call python script on excel vba?, is a python program that takes an excel spreadsheet, cleans it, and outputs it into a new spreadsheet. 

## Writing the Script
**How to read dataset from local computer file  **
Solution: Had to add 'r' next to the file path to convert normal string to raw string
ex. df = pd.read_csv(r"C:\Users\nandika\Desktop\homeprices.csv")
https://github.com/jupyter/notebook/issues/3805
https://realpython.com/python-data-cleaning-numpy-pandas/


https://stackoverflow.com/questions/44462209/how-to-insert-a-variable-value-in-a-string-in-python


Possible concerns: Being unable to overwrite excel spreadsheet using df.to_excel
https://www.youtube.com/watch?v=zwFYdf7GUdc

##Excel Side


**How to execute python script from Excel via VBA. User will click buttons that execute python script. **
https://docs.xlwings.org/en/stable/vba.html

Accessing VBA 


shortcut = Alt + F11
https://www.youtube.com/watch?v=JLQ8OuW0FlY

**Creating visual basic button **


https://www.youtube.com/watch?v=dmdolFcS-fI


Using  

df.to_excel(r'\Users\Admin\Downloads\output.xlsx')

The permission error was not about overwriting an existing spreadsheet, it was becasue the spreadsheet was currently open. Just needs to be closed


All the width has be defaulted to 8.11-- i need to change it to at least 20


Dealing with error if columns have already been removed
https://stackoverflow.com/questions/59116716/df-drop-if-it-exists




file = 'Survey_Responses_Nov_6,_2020.csv'
df = pd.read_csv(r'\Users\Admin\Downloads\{}'.format(file))



get username using python
https://stackoverflow.com/questions/842059/is-there-a-portable-way-to-get-the-current-username-in-python


find latest file but i wanted to file the filepath specifically --- Find filepath of latest file in Downloads 
https://stackoverflow.com/questions/50504315/finding-latest-file-in-a-folder-using-python


Remove columns that contain the string "Caption"



to_drop = ['HOME_STREET2', 'HOME_STREET3', 'QUESTION_47','QUESTION_49', 'QUESTION_54', 'QUESTION_56']

https://stackoverflow.com/questions/56754831/drop-columns-if-rows-contain-a-specific-value-in-pandas