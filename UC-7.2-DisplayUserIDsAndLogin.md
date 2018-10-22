<table>
  <tr>
    <td>Use Case Name</td>
    <td>UC 7.2 DisplayUserIDsAndLogin</td>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>Patients, Care Providers</td>
  </tr>
  <tr>
    <td>Goal</td>
    <td>On opening app, display current user accounts.</td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>User opens app.</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>Users exist.</td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>User list is displayed; user can select account and login.</td>
  </tr>
  <tr>
    <td>Basic Flow</td>
    <td>
        <ul>
            <li>1. User opens the app</li>
            <li>2. System displays user accounts.</li>
            <li>3. User selects account to login.</li>
            <li>4. System opens that account.</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td>Exceptions</td>
    <td>
       <ul>
          <li>2. If no accounts exist.</li>
          <li>2.1 System displays message stating no accounts exist.</li>
          <li>2.2 System prompts user to create an account.</li>   
       </ul>
    </td>
  </tr>
  <tr>
    <td>Related Items</td>
    <td>
       <ul>
          <li>UC 1.1 - 7.1</li>
       </ul>
    </td>
  </tr>
</table>  