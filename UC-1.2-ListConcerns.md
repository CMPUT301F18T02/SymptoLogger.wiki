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
    <td>
        <ul>
            <li>1. System prompts user to log in.</li>
            <li>2. User logs in.</li>
            <li>3. System displays the list of concerns that the patient has entered, showing title, date and number of records in this concern.</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td>Exceptions</td>
    <td> 
        <ul>
            <li>3.1 The user has no concerns on their account</li>
            <li>3.1.1 System displays message "no concerns".</li>
            <li>3.1.2 System gives user the option to add a new concern.</li>
            <li>3.2 If care providers are not assigned to a patient.</li>
            <li>3.2.1 System does not display list of concerns for that patient.</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td>Related Items</td>
    <td>
        <ul>
            <li>UC 1.3</li>
            <li>US 01.02.01</li>
        </ul>
    </td>
  </tr>
</table>