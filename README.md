# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"

## COMMAND AND OUTPUT
<img width="2103" height="748" alt="image" src="https://github.com/user-attachments/assets/630eac09-4e36-483a-9bb1-2ee1101c3c52" />


Remove the directory "my-folder"

## COMMAND AND OUTPUT
<img width="645" height="160" alt="image" src="https://github.com/user-attachments/assets/1d580f95-f35e-47b0-861f-9827f5b41b37" />


Create the file Rose.txt

## COMMAND AND OUTPUT
<img width="1716" height="917" alt="image" src="https://github.com/user-attachments/assets/ce93be45-d333-4571-8985-22976d7882d3" />


Create the file hello.txt using echo and redirection

## COMMAND AND OUTPUT
<img width="649" height="69" alt="image" src="https://github.com/user-attachments/assets/f8dc3ae0-15e5-4b71-9a52-a674b610abe4" />

Copy the file hello.txt into the file hello1.txt

## COMMAND AND OUTPUT
<img width="608" height="71" alt="image" src="https://github.com/user-attachments/assets/93702f7f-1110-42bc-b97d-74d13e885be4" />

Remove the file hello1.txt

## COMMAND AND OUTPUT
<img width="586" height="109" alt="image" src="https://github.com/user-attachments/assets/27b82d5f-828a-4b86-93f0-c6968961685c" />

List out the file hello1.txt in the current directory

## COMMAND AND OUTPUT
<img width="648" height="323" alt="image" src="https://github.com/user-attachments/assets/4ba9ef10-eee1-4c76-9cf9-54af176254d2" />

List out all the associated file extensions 

## COMMAND AND OUTPUT
<img width="640" height="134" alt="image" src="https://github.com/user-attachments/assets/74da5bd9-75ae-4487-8e65-c77eae93b31c" />


## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".





## OUTPUT
<img width="524" height="43" alt="image" src="https://github.com/user-attachments/assets/9e051407-78ff-420c-8edc-27124153ad18" />



Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.



## OUTPUT
<img width="544" height="138" alt="image" src="https://github.com/user-attachments/assets/f7a82d63-0745-4482-8b2a-ee9b1002b647" />




Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.




## OUTPUT
<img width="526" height="110" alt="image" src="https://github.com/user-attachments/assets/717e0297-e81d-4045-8923-65a9a808cd3c" />




Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## OUTPUT
<img width="622" height="132" alt="image" src="https://github.com/user-attachments/assets/ba55aacf-7e05-4368-873d-2ea1f52d256d" />


Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.


## OUTPUT

<img width="521" height="234" alt="image" src="https://github.com/user-attachments/assets/f6ce38de-d485-495a-a5ed-f5c4e8f0d568" />


# RESULT:
The commands/batch files are executed successfully.

