<table>
  <tr>
    <td>Use Case Name</td>
    <td>UC 7.1 CareProviderAddPatient</td>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>Care Providers</td>
  </tr>
  <tr>
    <td>Goal</td>
    <td>The care provider is able to add a patient they are assigned to.</td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>Care Provider selects add patient option.</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>Care Provider is logged in and has been assigned to that patient. Care provider knows user id of patient.</td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>The new patient has been added to the care provider's list of patients.</td>
  </tr>
  <tr>
    <td>Basic Flow</td>
    <td>
        <ul>
            <li>1. Care Provider logs in.</li>
            <li>2. System shows list of assigned patients and option to add new patient.</li>
            <li>3. Care provider selects add new patient option.</li>
            <li>4. System prompts care provider to enter user id of patient.</li>
            <li>5. Care provider enters the user id of the patient.</li>
            <li>6. System prompts for confirmation.</li>
            <li>7. Care provider confirms.</li> 
            <li>8. System adds the patient to the care provider's list of assigned patients.</li>
            <li>9. Care provider can now view that patient in his/her list of patients and view their concerns.</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td>Exceptions</td>
    <td>
       <ul>
          <li>5. If user id does not exist</li>
          <li>5.1 System displays error message.</li>
          <li>5.2 System returns to step 4.</li>   
       </ul>
    </td>
  </tr>
  <tr>
    <td>Related Items</td>
    <td>
       <ul>
          <li>US 07.01.01</li>
       </ul>
    </td>
  </tr>
</table>  