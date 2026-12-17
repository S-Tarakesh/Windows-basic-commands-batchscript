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
```
mkdir my-folder
```
<img width="1472" height="732" alt="image" src="https://github.com/user-attachments/assets/d6b16a70-deca-4d0e-82c8-231cf52706ab" />

Remove the directory "my-folder"

## COMMAND AND OUTPUT
```
rmdir my-folder
```
<img width="1481" height="597" alt="image" src="https://github.com/user-attachments/assets/e27b5341-1587-43cd-8d3b-5179780c1aba" />

Create the file Rose.txt

## COMMAND AND OUTPUT
```
COPY CON Rose.txt
A clock in a office can never get stolen
Too many employees watch it all the time
^Z
```
<img width="1476" height="711" alt="image" src="https://github.com/user-attachments/assets/a9b8b927-cd50-4648-bb2b-eaa4101272b9" />

Create the file hello.txt using echo and redirection

## COMMAND AND OUTPUT
```
echo “hello world” > hello.txt
```
<img width="1472" height="711" alt="image" src="https://github.com/user-attachments/assets/44cbfdad-d1b7-4c87-8f63-96309256a461" />

Copy the file hello.txt into the file hello1.txt

## COMMAND AND OUTPUT
```
copy hello.txt hello1.txt
```

<img width="1452" height="577" alt="image" src="https://github.com/user-attachments/assets/98f97830-770d-421d-829c-6a7ef004a4d9" />

Remove the file hello1.txt

## COMMAND AND OUTPUT
```
del hello1.txt
```

<img width="1467" height="607" alt="image" src="https://github.com/user-attachments/assets/4de8274f-06e5-4eb7-b25c-a79e7cb1fb2b" />

List out the file hello1.txt in the current directory

## COMMAND AND OUTPUT
```
dir hello1.txt
```

<img width="910" height="685" alt="image" src="https://github.com/user-attachments/assets/0b8e52d6-eba3-49b7-9a9e-423f0deb75b6" />

List out all the associated file extensions 

## COMMAND AND OUTPUT
```
assoc|more
```

<img width="702" height="712" alt="image" src="https://github.com/user-attachments/assets/aa2885bc-78c3-4e33-a46a-b7e198295844" />


Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT
```
fc hello.txt Rose.txt
```

<img width="755" height="380" alt="image" src="https://github.com/user-attachments/assets/7a1cb4d4-e529-4688-8325-3c1305c2edf5" />

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".
```
@echo off
set name=John
echo Hello, %name%!
pause
```




## OUTPUT

<img width="627" height="312" alt="image" src="https://github.com/user-attachments/assets/3d2e4152-f3f6-4629-aaec-7c2efe0ffc18" />



Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.
```
@echo off
:main
set /p number=Enter a number: 
rem Calculate remainder when divided by 2
set /a remainder=%number% %% 2
if %remainder%==1 (
    echo %number% is an odd number.
) else (
    echo %number% is not an odd number.
)
:choice
set /p continue=Do you want to check another number? (Y/N): 
if /i "%continue%"=="Y" goto main
if /i "%continue%"=="N" goto end
echo Invalid choice, please enter Y or N.
goto choice
:end
echo Thank you for using the odd number checker!
pause

```


## OUTPUT

<img width="906" height="695" alt="image" src="https://github.com/user-attachments/assets/6c5e85c2-3c16-43f7-b175-0746b90b669d" />




Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.
```
@echo off
for %%i in (1 2 3 4 5) do (
    echo Number: %%i
)
pause
```



## OUTPUT


<img width="1016" height="561" alt="image" src="https://github.com/user-attachments/assets/71e8fd3c-47a4-41f0-8487-70a1a5fc05ba" />



Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):
```
@echo off
if exist sample.txt (
    echo sample.txt exists.
) else (
    echo sample.txt does not exist.
)
pause

```
## OUTPUT

<img width="835" height="327" alt="image" src="https://github.com/user-attachments/assets/fb16ab4a-1ba2-4a25-bace-7c989e06f245" />


Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.
```
@echo off
:menu
echo 1. Say Hello
echo 2. Create a File
echo 3. Exit
set /p choice=Choose an option: 
if "%choice%"=="1" goto hello
if "%choice%"=="2" goto createfile
if "%choice%"=="3" goto end

:hello
echo Hello, World!
goto menu

:createfile
echo Creating a file...
echo This is a new file > newfile.txt
goto menu
:end
echo Goodbye!
pause

```

## OUTPUT

<img width="750" height="682" alt="image" src="https://github.com/user-attachments/assets/fc01c907-35e1-485c-bbd7-0eb9c132d6cb" />



# RESULT:
The commands/batch files are executed successfully.

