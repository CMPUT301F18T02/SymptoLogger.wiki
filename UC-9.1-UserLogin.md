<table>
  <tr>
    <td>Use Case Name</td>
    <td>UC 9.1 UserLogin</td>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>Patients, Care Providers</td>
  </tr>
  <tr>
    <td>Goal</td>
    <td>The user is able to login securely without needing to memorize a password.</td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>The user opens the app and selects sign in.</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>App is running</td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>User has logged in; securely, even without password.</td>
  </tr>
  <tr>
    <td>Basic Flow</td>
    <td>
        <ul>
            <li>1. User opens the app.</li>
            <li>2. System displays welcome screen and login options.</li>
            <li>3. User selects sign in.</li>
            <li>4. System prompts user for their username.</li>
            <li>5. User enters their username.</li>
            <li>6. System checks information and logs user in.</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td>Exceptions</td>
    <td>
       <ul>
          <li>6. If there is an error on login.</li>
          <li>6.1 System displays error message, returns to step 4.</li>   
       </ul>
    </td>
  </tr>
  <tr>
    <td>Related Items</td>
    <td>
       <ul>
          <li>US 03.04.01</li>
       </ul>
    </td>
  </tr>
</table>  