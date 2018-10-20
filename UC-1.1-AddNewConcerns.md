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
  <tr>
    <td>Related Items</td>
    <td>
       <ul>
          <li>US 01.01.01, 01.01.02, 01.01.03</li>
       </ul>
    </td>
  </tr>
</table>  