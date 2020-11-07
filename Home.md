
First problem: Unable to read dataset from local computer file. 
Solution: Had to add 'r' next to the file path to convert normal string to raw string
ex. df = pd.read_csv(r"C:\Users\nandika\Desktop\homeprices.csv")
https://github.com/jupyter/notebook/issues/3805