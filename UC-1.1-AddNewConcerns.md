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
    <td>User clicks the button to add a new concern.
System prompts user to enter a title.
User enters title.
System prompts user for description.
User enters description.
System prompts user for the date.
User enters the date. 
System gives user the option to add a comment.
User clicks finish.</td>
  </tr>
  <tr>
    <td>Exceptions</td>
    <td>3. If user enters title longer than 30 characters.
3.1 System displays error message
3.2 System returns to step 2
5 If user enters description longer than 300 characters.
5.1 System displays error message
5.2 System returns to step 4   
</td>
  </tr>
</table>  