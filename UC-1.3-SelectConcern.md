<table>
    <tr>
        <td>Use Case Name</td>
        <td>UC 1.3 SelectConcerns</td>
    </tr>
        <td>Participating Actors</td>
        <td>Care Providers, Patients</td>
    <tr>
        <td>Goal</td>
        <td>Patients and Care Providers will be able to select a concern from the list of concerns in their list view.</td>
    </tr>
        <td>Trigger</td>
        <td>Patients/Care Providers select item from list view.</td>
    <tr>
        <td>Precondition</td>
        <td>Patients/Care Providers have logged in and the patient being viewed has concerns in their list view.</td>
    </tr>
        <td>Postcondition</td>
        <td>Patients/Care Providers will see the details or records associated with that concern.</td>
    <tr>
        <td>Basic Flow</td>
        <td>
            <ul>
                <li>1. User opens patient list view.</li>
                <li>2. System displays list of concerns.</li>
                <li>3. User selects item from list view.</li>
                <li>4. System opens the details page for that concern.</li>
                <li>5. User views details and associated records for that concern.</li>
            </ul>
        </td>
    </tr>
        <td>Exceptions</li>
        <td>
            <ul>
                <li>2. If the patient has no concerns in the list view.</li>
                <li>2.1 System displays "No Concerns."</li>
                <li>2.2 System gives user the option of exiting.</li>
            </ul>
        </td>
    <tr>
        <td>Related Items</td>
        <td>
            <ul>
                <li>UC 1.2</li>
                <li>US 02.01.01, 07.01.02</li>
            </ul>
        </td>
    </tr>
</table>