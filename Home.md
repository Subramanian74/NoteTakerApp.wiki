This app will act as the single repository, for the NoteTakerApp. The Android app code contained in this repository includes will aim to include the following features:

1) A main screen to view all saved notes, plus buttons to create a new note, edit/delete a selected note.

2) The 'Create Note' button will take the user to a new screen, where the user can compose a new text-only note and save it. This save would persist after the app is closed.

3) The 'Edit Note' button will be disabled by default. Once the user selects a saved note, the edit button would be enabled. On clicking this button, the user would be allowed to modify the existing data in the note and save it.

4) The 'Delete Note' button will be disabled by default. Once the user selects a saved note, the delete button would be enabled. On clicking this button, the selected note would be deleted.

5) The 'View Note' button will be disabled by default. Once the user selects a saved note, the view note button would be enabled. On clicking this button, the selected note would be viewed. When the note is viewed, options to edit it would be disabled.


Extensions:

1) Different colors for every note and button. 

2) View Multiple notes at once.

3) Email note/Send it as a text message.


Design Decisions:

1) Architecture: I decided to use the MVC architecture. It was implemented as follows:

![mvc](/uploads/f3eb7121e891c35035a9bb63f62e604b/mvc.png)

(Source: http://www.ibm.com/developerworks/library/mo-prototype-watson/figure2.png)

The app clearly demarcates between design and implementation.

2) Code Refactoring and Java docs: Extensive code refactoring was done to remove redundant code, introduce input validation and optimize the code using best practices. Java docs has been used optimally, with all classes, methods and individual components explained with block comments. This would enable any new user to easily read and understand the code.

3) UI Development: I have taken care not to use menus and long presses anywhere in this app. Instead, I have put in simple buttons and single presses to make sure that the UI is easy to understand and use. A major design decision was to use a Recycler View instead of a simple list view. Though it took a while to understand the process, the result was fruitful since the look and feel of the app was significantly improved by it. Instead of viewing all the available notes as a list, they are being displayed in blocks, which displays a preview of their content without having to view the note. Hence, multiple notes can be viewed by the user in the main screen itself. Also, selecting a note currently provides a better user experience, as the UI clearly responds to selection and deselection of a note. Different colors were used for buttons and notes, to provide better aesthetic features.

4) Database Design: Instead of file handling, external storage or shared preferences, I decided to use SQlite database, keeping robustness and scalability in mind. This approach resulted in safer data storage, better error handling and the usage of queries.

5) Online resources: I have referred to developer.android.com for learning about all features used in this app. For other doubts regarding java code, databases and testing, I referred to links on stackoverflow.com. 
Database guide was referred from: http://www.techotopia.com/index.php/An_Android_Studio_SQLite_Database_Tutorial
Testing guide: https://github.com/googlesamples/android-testing

6) Extensions: I decided to use three extensions. Viewing multiple notes is the only complex extension added. Coloring the notes and emailing a note were fairly simple. I did not focus on adding a more difficult extension since I did not want to complicate my code and introduce errors in the minimum required features.

MIT licensing has been added to this project. For licensing information, please refer to LICENSE file under Files tab.
https://opensource.org/licenses/MIT