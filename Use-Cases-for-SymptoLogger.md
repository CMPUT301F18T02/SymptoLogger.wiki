<table>
  <tr>
    <td>Use Case Name</td>
    <td>UC 1.1 AddNewConcerns</td>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>Patients, Care Providers</td>
  </tr>
  <tr>
    <td>Goal</td>
    <td>The user must be able to add new concerns (title, description, date), and an optional comment.</td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>User clicks add concern button</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>User has logged in</td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>A new concern has been added, including the title, description, and date.</td>
  </tr>
  <tr>
    <td>Basic Flow</td>
    <td>
        <ul>
            <li>1. User clicks the button to add a new concern.</li>
            <li>2. System prompts user to enter a title.</li>
            <li>3. User enters title.</li>
            <li>4. System prompts user for description.</li>
            <li>5. User enters description.</li>
            <li>6. System prompts user for the date.</li>
            <li>7. User enters the date.</li> 
            <li>8. System gives user the option to add a comment.</li>
            <li>9. User clicks finish.</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td>Exceptions</td>
    <td>
       <ul>
          <li>3. If user enters title longer than 30 characters.</li>
          <li>3.1 System displays error message.</li>
          <li>3.2 System returns to step 2.</li>
          <li>5 If user enters description longer than 300 characters.</li>
          <li>5.1 System displays error message.</li>
          <li>5.2 System returns to step 4.</li>   
       </ul>
    </td>
  </tr>
</table>  

***

<table>
  <tr>
    <td>Use Case Name</td>
    <td>UC 1.2 ListConcerns</td>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>Patients, Care Providers</td>
  </tr>
  <tr>
    <td>Goal</td>
    <td>Users (patients and care providers) will be able to see a list of concerns, displaying title, date and the number of records associated</td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>User logs in.</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>The user has logged in (for Care Providers, they are assigned to that patient).</td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>The user is able to see all of the concerns that they have entered.</td>
  </tr>
  <tr>
    <td>Basic Flow</td>
    <td>System prompts user to log in.
User logs in.
System displays the list of concerns that the patient has entered, showing title, date and number of records in this concern.</td>
  </tr>
  <tr>
    <td>Exceptions</td>
    <td> 
<ul>
<li>3.1 The user has no concerns on their account
<li>3.1.1 System displays message "no concerns".</li>
<li>3.1.2 System gives user the option to add a new concern.</li>
<li>3.2 If care providers are not assigned to a patient.</li>
<li>3.2.1 System does not display list of concerns for that patient.</li>
</ul>
</td>
  </tr>
  <tr>
    <td>Related Items</td>
    <td>UC 1.3</td>
  </tr>
</table>

***

<table>
    <tr>
        <td>Use Case Name</td>
        <td>UC 1.3 SelectConcerns</td>
    </tr>
        <td>Participating Actors</td>
        <td>Care Providers, Patients</td>
    <tr>
        <td>Goal</td>
        <td>Patients and Care Providers will be able to select a concern from the list of concerns in their list view.</td>
    </tr>
        <td>Trigger</td>
        <td>Patients/Care Providers select item from list view.</td>
    <tr>
        <td>Precondition</td>
        <td>Patients/Care Providers have logged in and the patient being viewed has concerns in their list view.</td>
    </tr>
        <td>Postcondition</td>
        <td>Patients/Care Providers will see the details or records associated with that concern.</td>
    <tr>
        <td>Basic Flow</td>
        <td>
            <ul>
                <li>1. User opens patient list view.</li>
                <li>2. System displays list of concerns.</li>
                <li>3. User selects item from list view.</li>
                <li>4. System opens the details page for that concern.</li>
                <li>5. User views details and associated records for that concern.</li>
            </ul>
        </td>
    </tr>
        <td>Exceptions</li>
        <td>
            <ul>
                <li>2. If the patient has no concerns in the list view.</li>
                <li>2.1 System displays "No Concerns."</li>
                <li>2.2 System gives user the option of exiting.</li>
            </ul>
        </td>
    <tr>
        <td>Related Items</td>
        <td>UC 1.2</td>
    </tr>
</table>

***

<table>
    <tr>
        <td>Use Case Name</td>
        <td>UC 1.4 AddGeoLocation</td>
    </tr>
        <td>Participating Actors</td>
        <td>Patients</td>
    <tr>
        <td>Goal</td>
        <td>Patient is able to add a geographic location to a record.</td>
    </tr>
        <td>Trigger</td>
        <td>Patient selects add geographic location option from concern description screen.</td>
    <tr>
        <td>Precondition</td>
        <td>Patient has logged in, and has selected a concern from the list view.</td>
    </tr>
        <td>Postcondition</td>
        <td>A geographic location has been associated with the record/concern on a map.</td>
    <tr>
        <td>Basic Flow</td>
        <td>
            <ul>
                <li>1. System displays list view of all concerns.</li>
                <li>2. Patient selects a concern.</li>
                <li>3. System opens concern details screen.</li>
                <li>4. Patient selects add geographic location option.</li>
                <li>5. System dispays list of records</li>
                <li>6. Patient selects record.</li>
                <li>7. System displays a map and allows patient to select a geographic location.</li>
                <li>8. Patient selects location.</li>
                <li>9. System adds location to record.</li>
            </ul>
        </td>
    </tr>
        <td>Exceptions</li>
        <td>
            <ul>
                <li>1. If the patient has no concerns in the list view.</li>
                <li>1.1 System displays "No Concerns."</li>
                <li>1.2 System gives user the option of exiting.</li>
                <li>5. If no records present.</li>
                <li>5.1 System displays no records message.</li>
                <li>5.2 System allows patient to add new record to concern or exit.</li>
            </ul>
        </td>
    <tr>
        <td>Related Items</td>
        <td>
            <ul>
                <li>UC 1.2, 1.3</li>
                <li>US 02.03.01</li>
            </ul>
        </td>
    </tr>
</table>

***

<table>
    <tr>
        <td>Use Case Name</td>
        <td>UC 1.5 PatientEditConcern</td>
    </tr>
    <tr>
        <td>Participating Actors</td>
        <td>Patient</td>
    </tr>
    <tr>
        <td>Goal</td>
        <td>Patient is able to modify a concern (adding comments, records, pictures, deleting the concern or a record, etc.).</td>
    </tr>
    <tr>
        <td>Trigger</td>
        <td>Patient selects edit concern option</td>
    </tr>
    <tr>
        <td>Precondition</td>
        <td>Patient has logged in and selected a concern.</td>
    </tr>
    <tr>
        <td>Postcondition</td>
        <td>Concern has been modified.<td>
    </tr>
    <tr>
        <td>Basic Flow</td>
        <td>
            <ul>
                <li>1. System displays concern details page.</li>
                <li>2. User selects edit concern option.</li>
                <li>3. System opens screen with editable fields.</li>
                <li>4. Patient edits desired fields and makes additions/deletions.</li>
                <li>5. Patient clicks save button.</li>
                <li>6. System prompts patient to confirm.</li>
                <li>7. Patient confirms.</li>
                <li>8. System saves records and returns to description screen.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Exceptions</li>
        <td>
            <ul>
                <li>4. If patient violates constraints on title/comment length.</li>
                <li>4.1 System displays error message.</li>
                <li>4.2 System does not update record.</li>
                <li>4.3 System returns to step 3.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Related Items</td>
        <td>
            <ul>
                <li>UC 1.1, 1.2, 1.3</li>
            </ul>
        </td>
    </tr>
</table>

***

<table>
    <tr>
        <td>Use Case Name</td>
        <td>UC 1.6 ViewBodyModel</td>
    </tr>
    <tr>
        <td>Participating Actors</td>
        <td>Patients, Care Providers</td>
    </tr>
    <tr>
        <td>Goal</td>
        <td>Allows Patients and Care Providers to view models of patient displaying where photos have been taken.</td>
    </tr>
    <tr>
        <td>Trigger</td>
        <td>User selects view model option</td>
    </tr>
    <tr>
        <td>Precondition</td>
        <td>User is logged in and is viewing concern details; for Care Providers, they have been assigned to that patient.</td>
    </tr>
    <tr>
        <td>Postcondition</td>
        <td>User is able to view model (front and back) of patient displaying where photos were taken.</td>
    </tr>
    <tr>
        <td>Basic Flow</td>
        <td>
            <ul>
                <li>1. System displays concern details screen.</li>
                <li>2. User selects view model option.</li>
                <li>3. System displays model view.</li>
                <li>4. User selects which view they want, front or back.</li>
                <li>5. System displays desired view.</li>
                <li>6. User selects body part on model to see photos pertaining to that body part.</li>
                <li>7. System displays list of photo records pertaining to the body part.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Exceptions</td>
        <td>
            <ul>
                <li>7. If no photos associated with the body part.</li>
                <li>7.1 System diisplays no photos message.</li>
                <li>7.2 Patient has option to add photo or go back.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Related Items</td>
        <td>
            <ul>
                <li>UC 1.2, 1.3, 1.5</li>
            </ul>
        </td>
    </tr>
</table>

***

<table>
    <tr>
        <td>Use Case Name</td>
        <td>UC 1.7 UserContactInfo</td>
    </tr>
    <tr>
        <td>Participating Actors</td>
        <td>Patiens, Care Providers</td>
    </tr>
    <tr>
        <td>Goal</td>
        <td>Display the contact information depending on the user that is selected.</td>
    </tr>
    <tr>
        <td>Trigger</td>
        <td>User selects user id to view.</td>
    </tr>
    <tr>
        <td>Precondition</td>
        <td>User is logged in and is on a screen where user ids are displayed.</td>
    </tr>
    <tr>
        <td>Postcondition</td>
        <td>Corresponding contact details are displayed.</td>
    </tr>
    <tr>
        <td>Basic Flow</td>
        <td>
            <ul>
                <li>1. System displays screen where user id is visible (e.g. login screen, concern description screen.)</li>
                <li>2. User indicates they wish to view contact details for a userid.</li>
                <li>3. System displays contact details (email address and phone number) for that user.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Exceptions</td>
        <td><ul></ul></td>
    </tr>
    <tr>
        <td>Related Items</td>
        <td>
            <ul>
                <li></li>
            </ul>
        </td>
    </tr>
</table>
