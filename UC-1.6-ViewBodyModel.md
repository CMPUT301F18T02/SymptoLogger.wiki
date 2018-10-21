<table>
    <tr>
        <td>Use Case Name</td>
        <td>UC 1.6 ViewBodyModel</td>
    </tr>
    <tr>
        <td>Participating Actors</td>
        <td>Patients, Care Providers</td>
    </tr>
    <tr>
        <td>Goal</td>
        <td>Allows Patients and Care Providers to view models of patient displaying where photos have been taken.</td>
    </tr>
    <tr>
        <td>Trigger</td>
        <td>User selects view model option</td>
    </tr>
    <tr>
        <td>Precondition</td>
        <td>User is logged in and is viewing concern details; for Care Providers, they have been assigned to that patient.</td>
    </tr>
    <tr>
        <td>Postcondition</td>
        <td>User is able to view model (front and back) of patient displaying where photos were taken.</td>
    </tr>
    <tr>
        <td>Basic Flow</td>
        <td>
            <ul>
                <li>1. System displays concern details screen.</li>
                <li>2. User selects view model option.</li>
                <li>3. System displays model view.</li>
                <li>4. User selects which view they want, front or back.</li>
                <li>5. System displays desired view.</li>
                <li>6. User selects body part on model to see photos pertaining to that body part.</li>
                <li>7. System displays list of photo records pertaining to the body part; body part will remain highlighted while viewing list of photos.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Exceptions</td>
        <td>
            <ul>
                <li>7. If no photos associated with the body part.</li>
                <li>7.1 System diisplays no photos message.</li>
                <li>7.2 Patient has option to add photo or go back.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Related Items</td>
        <td>
            <ul>
                <li>UC 1.2, 1.3, 1.5</li>
                <li>US 02.09.01, 11.01.01, 11.02.01, 11.03.01, 11.04.01</li>
            </ul>
        </td>
    </tr>
</table>
