<table>
    <tr>
        <td>Use Case Name</td>
        <td>UC 4.1 SearchConcerns</td>
    </tr>
    <tr>
        <td>Participating Actors</td>
        <td>Patients, Care Providers</td>
    </tr>
    <tr>
        <td>Goal</td>
        <td>User is able to search for records that have certain keywords.</td>
    </tr>
    <tr>
        <td>Trigger</td>
        <td>User hits search.</td>
    </tr>
    <tr>
        <td>Precondition</td>
        <td>User has selected search feature and has entered keywords in the search bar. Options: include geographic location and/or body parts in search.</td>
    </tr>
    <tr>
        <td>Postcondition</td>
        <td>Search results matching criteria are displayed.</td>
    </tr>
    <tr>
        <td>Basic Flow</td>
        <td>
            <ul>
                <li>1. User selects search feature.</li>
                <li>2. System prompts user to enter keywords.</li>
                <li>3. User enters keywords (and optionally geo-location and/or body part)</li>
                <li>4. System allows user to hit search.</li>
                <li>5. User hits search.</li>
                <li>6. System searches all records (pertaining to a patient), meeting the criteria and displays to the user.</li>
                <li>7. User views returned results.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Exceptions</td>
        <td>
            <ul>
                <li>6. If no results match keyword.</li>
                <li>6.1 System prints message stating no results.</li>
                <li>6.2 System returns to step 2.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Related Items</td>
        <td>
            <ul>
                <li>US 04.01.01, 04.02.01, 04.03.01</li>
            </ul>
        </td>
    </tr>
</table>
