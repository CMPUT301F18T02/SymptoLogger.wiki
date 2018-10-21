<table>
    <tr>
        <td>Use Case Name</td>
        <td>UC 2.4 CareProviderAddComments</td>
    </tr>
    <tr>
        <td>Participating Actors</td>
        <td>Care Providers</td>
    </tr>
    <tr>
        <td>Goal</td>
        <td>Allow care providers to add comments to patients' concerns.</td>
    </tr>
    <tr>
        <td>Trigger</td>
        <td>Care Provider selects add comment option.</td>
    </tr>
    <tr>
        <td>Precondition</td>
        <td>Care Provider is logged in, is assigned to the patient, and is viewing the patient's concern.</td>
    </tr>
    <tr>
        <td>Postcondition</td>
        <td>Care provider's comment is added to their patient's concern.</td>
    </tr>
    <tr>
        <td>Basic Flow</td>
        <td>
            <ul>
                <li>1. System displays concern details screen.</li>
                <li>2. Care provider selects add comment option.</li>
                <li>3. System opens comment field.</li>
                <li>4. Care provider adds comment.</li>
                <li>5. System prompts care provider to save.</li>
                <li>6. Care provider clicks save.</li>
                <li>7. System saves comment and adds to concern with a timestamp.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Exceptions</td>
        <td>
            <ul>
                <li>4. If comment exceeds 300 characters.</li>
                <li>4.1 System displays error message.</li>
                <li>4.2 System discards comment.</li>
                <li>4.3 System returns to step 2</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Related Items</td>
        <td>
            <ul>
                <li>UC 1.1</li>
                <li>US 02.07.01, 02.08.01, 07.01.03</li>
            </ul>
        </td>
    </tr>
</table>
