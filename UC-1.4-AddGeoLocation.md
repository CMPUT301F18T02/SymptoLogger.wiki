<table>
    <tr>
        <td>Use Case Name</td>
        <td>UC 1.4 AddGeoLocation</td>
    </tr>
        <td>Participating Actors</td>
        <td>Patients</td>
    <tr>
        <td>Goal</td>
        <td>Patient is able to add a geographic location to a record.</td>
    </tr>
        <td>Trigger</td>
        <td>Patient selects add geographic location option from concern description screen.</td>
    <tr>
        <td>Precondition</td>
        <td>Patient has logged in, and has selected a concern from the list view. Patient has location services enabled.</td>
    </tr>
        <td>Postcondition</td>
        <td>A geographic location has been associated with the record/concern on a map.</td>
    <tr>
        <td>Basic Flow</td>
        <td>
            <ul>
                <li>1. System displays list view of all concerns.</li>
                <li>2. Patient selects a concern.</li>
                <li>3. System opens concern details screen.</li>
                <li>4. Patient selects add geographic location option.</li>
                <li>5. System dispays list of records</li>
                <li>6. Patient selects record.</li>
                <li>7. System displays a map and allows patient to select a geographic location.</li>
                <li>8. Patient selects location.</li>
                <li>9. System adds location to record.</li>
            </ul>
        </td>
    </tr>
        <td>Exceptions</li>
        <td>
            <ul>
                <li>1. If the patient has no concerns in the list view.</li>
                <li>1.1 System displays "No Concerns."</li>
                <li>1.2 System gives user the option of exiting.</li>
                <li>4. If patient is offline/does not have location services.</li>
                <li>4.1 System displays error message stating that patient must be online.</li>
                <li>4.2 System returns to step 3.</li>
                <li>5. If no records present.</li>
                <li>5.1 System displays no records message.</li>
                <li>5.2 System allows patient to add new record to concern or exit.</li>
            </ul>
        </td>
    <tr>
        <td>Related Items</td>
        <td>
            <ul>
                <li>UC 1.2, 1.3</li>
                <li>US 02.03.01, 10.01.01</li>
            </ul>
        </td>
    </tr>
</table>