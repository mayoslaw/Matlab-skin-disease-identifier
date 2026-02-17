# App.mlapp - README.md
## Function
This app uses a machine-learning algorithm to identify skin diseases based on the photo. 
## Requirements
- Database toolbox in MATLAB must be downloaded

## Known issues
There has been several known issues regarding this app. 
- Error using sqlite Received exception upon attempting an operation. Exception: [Database database.db not found.]. Details: [connect(00000210858AA7D0)].
    - This error occurs if database cannot be opened from the directory. 
    - Ensure that database.db is located in the root directory only. 
    - If this does not work, copy path from database.db (Ctrl + Shift + C)
    ![Image describing how to copy as path](image.png)
    - This should look something like: "C:\University\Year 1\Term 1\ENGF0031 Design and Professional Skills I\Scenarios\Scenario 1\App\database.db"
    - In line 245 (or Ctrl + F to find .db), replace "database.db" with your path
    - It should look something like this:
    ![Image showing the startupFcn in MATLAB](image-1.png)


## Instructions to run
- Download database toolbox in MATLAB. Restart MATLAB. (if problem persists above, you might have to restart your computer).
- Ensure ddatabase.db is in root directory
- Run app.

## Example credentials:
- Username: Helian
- Password: 123

## Contact
There are no known issues apart from the ones listed above. Contact: susanna.law.25@ucl.ac.uk for any issues regarding SQL connection, as the app cannot run without a valid SQL connection. 