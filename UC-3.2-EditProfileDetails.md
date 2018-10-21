<table>
    <tr>
        <td>Use Case Name</td>
        <td>UC 3.2 EditProfileDetails</td>
    </tr>
    <tr>
        <td>Participating Actors</td>
        <td>Patients, Care Providers</td>
    </tr>
        <td>Goal</td>
        <td>Allow users to edit profile details.</td>
    </tr>
    <tr>
        <td>Trigger</td>
        <td>User selects edit profile option.</td>
    </tr>
    <tr>
        <td>Precondition</td>
        <td>User is logged in.</td>
    </tr>
    <tr>
        <td>Postcondition</td>
        <td>Profile information is updated.</td>
    </tr>
    <tr>
        <td>Basic Flow</td>
        <td>
            <ul>
                <li>1. User logs in.</li>
                <li>2. System displays list of patients or concerns, and options for how to proceed.</li>
                <li>3. User selects edit profile option.</li>
                <li>4. System opens profile screen.</li>
                <li>5. User edits information.</li>
                <li>6. System gives option to hit save.</li>
                <li>7. User hits save.</li>
                <li>8. System prompts user for confirmation.</li>
                <li>9. User confirms.</li>
                <li>10. System saves the new profile information.</li>
                <li>11. User returns to list view.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Exceptions</td>
        <td>
            <ul>
                <li>5. If user violates conditions in UC 3.1</li>
                <li>5.1 System prints error message with details of error (e.g. user id in use, user id too short, etc.)</li>
                <li>5.2 System returns to step 4.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Related Items</td>
        <td>
            <ul>
                <li>UC 3.1</li>
                <li>US 03.02.01</li>
            </ul>
    </tr>
</table>
