<table>
    <tr>
        <td>Use Case Name</td>
        <td>UC 6.2 DisplayRecordLocations</td>
    </tr>
    <tr>
        <td>Participating Actors</td>
        <td>Patient, Care Provider</td>
    </tr>
    <tr>
        <td>Goal</td>
        <td>Display a map of all records with a location tag (for a particular patient).</li>
    </tr>
    <tr>
        <td>Trigger</td>
        <td>User selects display map option.</td>
    </tr>
    <tr>
        <td>Precondition</td>
        <td>User is logged in and has access to patient records, and is viewing the records.</td>
    </tr>
    <tr>
        <td>Postcondition</td>
        <td>A map displays the records with location tags.</td>
    </tr>
    <tr>
        <td>Basic Flow<.<td>
        <td>
            <ul>
                <li>1. User is viewing a patient's records.</li>
                <li>2. System gives user the option to select view map option.</li>
                <li>3. User is able to view a map with records containing a location tag.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Exceptions</td>
        <td>
            <ul>
                <li>3. If no records for that patient have location tags.</li>
                <li>3.1 System displays empty map.</li>
                <li>3.2 System displays message saying no records with location tag.</li>
                <li>3.3 System prompts user to return to patient account screen.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Related Items</td>
        <td>
            <ul>
                <li>UC 1.4</li>
                <li>US 10.03.01</li>
            </ul>
        </td>
    </tr>
</table>