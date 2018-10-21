<table>
    <tr>
        <td>Use Case Name</td>
        <td>UC 6.1 ViewPhotos</td>
    </tr>
    <tr>
        <td>Participating Actors</td>
        <td>Patient, Care Provider</td>
    </tr>
    <tr>
        <td>Goal</td>
        <td>Photographs will be viewable for any record by both the patient and their care provider.</td>
    </tr>
    <tr>
        <td>Trigger</td>
        <td>User chooses the photo for viewing from model view screen on selected profile.</td>
    </tr>
    <tr>
        <td>Precondition</td>
        <td>User is logged in and has access to patient view. User is in the model view.</td>
    </tr>
    <tr>
        <td>Postcondition</td>
        <td>Corresponding photographs are displayed.</td>
    </tr>
    <tr>
        <td>Basic Flow</td>
        <td>
            <ul>
                <li>1. User opens model view.</li>
                <li>2. System displays model of patient.</li>
                <li>3. User selects body region.</li>
                <li>4. System displays list of photos corresponding to that body region.</li>
                <li>5. User selects photo for viewing.</li>
                <li>6. System displays the photograph.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Exceptions</td>
        <td>
            <ul>
                <li>4. No photographs.</li>
                <li>4.1 System displays no photographs message.</li>
                <li>4.2 System returns to step 2.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Related Items</td>
        <td>
            <ul>
                <li>US 09.02.01</li>
            </ul>
        </td>
    </tr>
</table>
