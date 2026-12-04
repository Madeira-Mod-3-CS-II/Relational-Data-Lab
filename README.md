# Relational Data Lab

## Reading CSV Data into a List of Lists

### Objective

In this lab, you will practice working with relational data stored in a CSV (Comma-Separated Values) file. You will write a Python function that reads data from a CSV file and converts it into a list of lists.

This exercise will help you understand how tabular data can be represented and manipulated using Python data structures.

### Lab Instructions

#### Part 1: Examine the Data

Locate the file named Main_State_Data.csv.

Open the file and examine its contents. Pay attention to:

- The column headers.
- The number of columns.
- The types of information stored in each column.

Remember that each row in a CSV file represents a record, and each column represents a field or attribute of that record.

#### Part 2: Write the Function

Create a Python function named ```relational_data(filename)``` in ```relations.py```. You need to write the docstring describing the interface for 
this function.

Your function must:

- Open and read the  filename passed as the parameter.
- Read the CSV data using the method we discussed in class.
- The header in the file should not be in your list of lists.
- Convert the contents of the CSV file into a list of lists.
- Each entry in each row should be a string.
- Return the resulting list of lists.

*Note:* Each inner list should represent one row from the CSV file.

*Important:* Your function must return the data. Simply printing the data is not sufficient.

#### Part 3: Test Your Function

Write code that calls your relational_data() function and stores the returned value in a variable. You should do this under the 
```if __name__ == "__main__":```. This will help with code organization and will keep your test code from dirtying the test harness in CodeGrade.

Verify that:

- The returned object is a list.
- Each record is represented as an individual list.
- The number of records matches the number of rows in the CSV file (accounting for whether the header is included).
- The data in each record corresponds to the appropriate columns in the original CSV file.

#### Part 4: Demonstrate Your Results

Display the following information via code in ```if __name__ == "__main__":```:
- typecast the year, month, and value to an integer in each row.
- The total number of rows returned.
- The first record in the list.
- The last record in the list.
- The number of fields in a record.

### Submission Requirements

Submit your Python source code containing:

- Your ```relational_data``` function with a docstring describing the interface for the function. 
- The code used demonstrating that your function works correctly.

Make sure you commit and push your work to your repository. This action will trigger a submission to CodeGrade.

**Outcomes:** When you finish this lab, you should be able to read relational data from a CSV file and represent that data as a Python list of lists. You should also understand how rows and columns in a relational dataset correspond to nested Python lists.