<table>
    <tr>
        <td>Use Case Name</td>
        <td>UC 5.1 SavingConcernsAndRecords</td>
    </tr>
    <tr>
        <td>Participating Actors</td>
        <td>Patients, Care Providers</td>
    </tr>
    <tr>
        <td>Goal</td>
        <td>Save the concerns or records that have been added or modified.</td>
    </tr>
    <tr>
        <td>Trigger</td>
        <td>User clicks save after adding or modifying a concern/record.</td>
    </tr>
    <tr>
        <td>Precondition</td>
        <td>User is logged in, and is viewing a concern/record.</td>
    </tr>
    <tr>
        <td>Postcondition</td>
        <td>Modified concern/record is saved to server.</td>
    </tr>
    <tr>
        <td>Basic Flow</td>
        <td>
            <ul>
                <li>1. User is viewing a concern/record.</li>
                <li>2. System allows user to modify concern/record (e.g. add comment, add record, etc.).</li>
                <li>3. User makes modifications.</li>
                <li>4. System allows user to select save.</li>
                <li>5. User selects save.</li>
                <li>6. System prompts user to confirm.</li>
                <li>7. User confirms.</li>
                <li>8. System saves information to server.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Exceptions</td>
        <td>
            <ul>
                <li>8. If the user is offline.</li>
                <li>8.1 System will notify user that they are offline.</li>
                <li>8.2 System will store unsynchronized record after user clicks save.</li>
                <li>8.3 When back online, system will synchronize with server.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Related Items</td>
        <td>
            <ul>
                <li>US 08.01.01</li>
            </ul>
        </td>
    </tr>
</table>
