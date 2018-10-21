<table>
    <tr>
        <td>Use Case Name</td>
        <td>UC 2.3 ViewPhotoSlideShow</td>
    </tr>
    <tr>
        <td>Participating Actors</td>
        <td>Patients, Care Providers</td>
    </tr>
    <tr>
        <td>Goal</td>
        <td>Allow user to view all of the photos for a record in slideshow format.</td>
    </tr>
    <tr>
        <td>Trigger</td>
        <td>User selects slideshow option from model viewer.</td>
    </tr>
    <tr>
        <td>Precondition</td>
        <td>User has logged in, selected a concern and is viewing the record. Care Providers are assigned to this patient.</td>
    </tr>
    <tr>
        <td>Postcondition</td>
        <td>Photos for an issue are viewable in slideshow format.</td>
    </tr>
    <tr>
        <td>Basic Flow</td>
        <td>
            <ul>
                <li>1. User opens model viewer.</li>
                <li>2. System displays model.</li>
                <li>3. User selects body part.</li>
                <li>4. System displays list of photos user can select, or option to view in slideshow format.</li>
                <li>5. User selects slideshow option.</li>
                <li>6. System opens slideshow, beginning with first photo.</li>
                <li>7. User clicks next to proceed, or previous to return to previous photo.</li>
                <li>8. System presents option to exit.</li>
                <li>9. When user is finished, selects exit.</li>
                <li>10. System returns to model view.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Exceptions</td>
        <td>
            <ul>
                <li>5. If no pictures present.</li>
                <li>5.1 System does not open slideshow viewer.</li>
                <li>5.2 System returns to step 4.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Related Items</td>
        <td>
            <ul>
                <li>UC 1.6, 2.1</li>
                <li>US 02.10.01</li>
            </ul>
        </td>
    </tr>
</table>
