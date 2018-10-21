<table>
    <tr>
        <td>Use Case Name</td>
        <td>UC 2.1 UploadPhotoOption</td>
    </tr>
    <tr>
        <td>Participating Actors</td>
        <td>Patient</td>
    </tr>
    <tr>
        <td>Goal</td>
        <td>Uploading photo(s) to a record.</td>
    </tr>
    <tr>
        <td>Trigger</td>
        <td>User chooses upload photo option</td>
    </tr>
    <tr>
        <td>Precondition</td>
        <td>Patient is logged in, and has selected a concern. Record is selected, or new record is created</td>
    </tr>
    <tr>
        <td>Postcondition</td>
        <td>Photograph is saved into the record and mapped to a body location on model.</td>
    </tr>
    <tr>
        <td>Basic Flow</td>
        <td>
            <ul>
                <li>1. System displays concern details screen.</li>
                <li>2. Patient selects add photo option.</li>
                <li>3. System displays model view of patient.</li>
                <li>4. Patient selects where on model photo corresponds to.</li>
                <li>5. System prompts patient to choose photo from directory or take photo now.</li>
                <li>6. Patient selects option for uploading or taking a photo.</li>
                <li>7. If patient selects take photo now, system opens camera. Otherwise, system opens photo directory.</li>
                <li>8. User takes photo, or selects photo from directory.</li>
                <li>9. System prompts for verification.</li>
                <li>10. Patient confirms.</li>
                <li>11. System stores photo in record.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Exceptions</td>
        <td>
            <ul>
                <li>9. If photo count exceeds 10 or photo exceeds 65536 bytes.</li>
                <li>9.1 System displays an error.</li>
                <li>9.2 System returns to step 5.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Related Items</td>
        <td>
            <ul>
                <li>UC 1.6</li>
                <li>US 02.06.01, 02.09.01, 09.01.01, 09.01.02, 09.03.01</li>
            </ul>
        </td>
    </tr>
</table>