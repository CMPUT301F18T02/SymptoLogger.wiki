<table>
    <tr>
        <td>Use Case Name</td>
        <td>UC 3.1 CreateNewProfile</td>
    </tr>
    <tr>
        <td>Participating Actors</td>
        <td>Patient, Care Provider</td>
    </tr>
    <tr>
        <td>Goal</td>
        <td>Add new profiles to the app.</td>
    </tr>
    <tr>
        <td>Trigger</td>
        <td>User opens the application and clicks add new profile option.</td>
    </tr>
    <tr>
        <td>Precondition</td>
        <td>The application is open.</td>
    </tr>
    <tr>
        <td>Postcondition</td>
        <td>System has created new profile.</td>
    </tr>
    <tr>
        <td>Basic Flow</td>
        <td>
            <ul>
                <li>1. User opens application.</li>
                <li>2. System displays the list of user profiles, if there are any.</li>
                <li>3. User selects add new profile option.</li>
                <li>4. System opens screen that collects profile information.</li>
                <li>5. User enters user id (8 char minimum).</li>
                <li>6. System allows user to select profile type (patient or care provider).</li>
                <li>7. User selects profile type.</li>
                <li>8. System allows user to enter email address and phone number.</li>
                <li>9. User enters email address and phone number.</li>
                <li>10. System allows user to select save option.</li>
                <li>11. User clicks save.</li>
                <li>12. System prompts user for confirmation.</li>
                <li>13. User confirms.</li>
                <li>14. System stores information and generates new profile.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Exceptions</td>
        <td>
            <ul>
                <li>5.1 If user id is already in use.</li>
                <li>5.1.1 System displays error message prompting user to pick new id.</li>
                <li>5.1.2 System returns to step 4.</li>
                <li>5.2 If user id is less than 8 characters.</li>
                <li>5.2.1 System displays error message.</li>
                <li>5.2.2 System returns to step 4.</li>
                <li>6. If profile type is  not selected.</li>
                <li>6.1 System displays error message.</li>
                <li>6.2 System returns to step 4.</li>
                <li>7. If user does not include contact information.</li>
                <li>7.1 System displays error message.</li>
                <li>7.2 System returns to step 4.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Related Items</td>
        <td>
            <ul>
                <li>US 03.01.01, 03.01.02, 03.01.03</li>
            </ul>
        </td>
    </tr>
</table>
