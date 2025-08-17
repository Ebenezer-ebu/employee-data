## 📌 Assignment Overview
This project demonstrates data processing, error handling, file handling in Python, and basic file handling in R.

You will:

- Import salary data.
- Create a Python function to retrieve employee details.
- Process data using a dictionary.
- Implement error handling.
- Export employee details into a CSV file, then zip the file into a folder named Employee Profile.
- Use R to unzip the folder and display the data.

⚙️ Requirements
### Python
- Python 3.8+
- Jupyter Notebook
- pandas
- csv
- zipfile

### R
- R installed (4.0+)
- utils package (default with R)

## ▶️ Running the Python Code
1. Open Jupyter Notebook
```
jupyter notebook
```
2. Open and run ```employee_notebook.ipynb```. The notebook contains:

- Data Import: Reads the ```Total.csv```.
- Employee Function: Accepts a name and returns details.
- Dictionary Processing: Maps employees to their salary details.
- Error Handling: Catches missing names or invalid lookups.
- Export & Zip: Creates ```NATHANIEL_FORD.csv``` for a specific employee and compresses it inside the ```Employee Profile``` folder.
3. After execution, you will find:
```
Employee_Profile.zip
```

## ▶️ Running the R Code
- Run the script unzip_employee.r
- This will unzip the file and display the employee details in the R console.

## 📝 Notes
- The project assumes only one CSV file is always exported
- Error handling ensures the program won’t crash if an employee is not found.
- You can replace ```NATHANIEL_FORD.csv``` with another dataset as long as it follows the same structure.