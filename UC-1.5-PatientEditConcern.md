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
        <td>Patient is able to modify a concern (adding comments, records, pictures, deleting the concern or a record, body location, etc.).</td>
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
        <td>Concern has been modified.</td>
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
                <li>8. System saves records, with a time stamp, and returns to description screen.</li>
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
                <li>US 01.03.01, 01.04.01, 01.05.01, 02.02.01, 02.04.01, 02.05.01, 02.08.01</li>
            </ul>
        </td>
    </tr>
</table>
