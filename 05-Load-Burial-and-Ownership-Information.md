# Load Burial and Ownership Information
Load burial and ownership information into the layers provided.
## Burials
Load your burial information into the Burials table and update key attributes.
### Load burials
```
Use the Append tool to load your data into the table.

1. In the Input Datasets parameter, click the drop-down and choose the input dataset or click Browse and to go the input dataset.

2. In the Field Matching Type parameter, click the drop-down and select Use the Field Map to reconcile schema differences. Map the fields from the input dataset to the target dataset. 

Note: The Burials table will be joined to the Gravesites layer based on the Gravesite ID field in order to establish a relationship. Ensure that a matching Gravesite ID is populated for each gravesite and burial you intend to join before proceeding.
```
### Selecting burials
### Assign Gravesite IDs
```
To assign Gravesite IDs to burial records, complete the following steps:

1. Open the Burials attribute table. Select the burials you want to update.

Note: If the Attributes pane does not display below use the ArcGIS Pro Selection tools to select the burials to be assigned Gravesite IDs.

2. Update the Gravesite ID for each of the burials.

Note: The Burials table will be joined to the Gravesites layer based on the Gravesite ID field in order to establish a relationship. Ensure that a matching Gravesite ID is populated for each gravesite and burial you intend to join before proceeding.

3. Click Apply.
```
### Join gravesites and burials
To establish a relationship between gravesites and burials, join them based on the shared Gravesite ID field.

Note: The Gravesite ID field is used to join and establish a relationship between the Gravesites layer and the Burials table. To ensure a successful join,the Gravesite ID for a gravesite must match exactly with the Gravesite ID of the associated burials. If you have not done so already, return to the Gravesites task to assign a Gravesite ID to each gravesite.
### Establish a relationship
To establish a relationship between gravesites and burials, use the pre-populated Calculate Field tool to copy the Gravesites.globalid field from the Gravesites layer into the Parent GlobalID field of the Burials table.

Under Expression, in the list of fields, double-click the Gravesites.globalid field to add it to the calculation, then click Run.
### Select burials without Parent GlobalID
Burials that were not assigned a Parent GlobalID can be selected and assigned to a gravesite manually.

In the Select Layer by Attribute tool, set the Expression to where Parent GlobalID is null, then click Run.
### Relate gravesites and burials manually
```
To establish a relationship between a gravesite and burial manually, complete the following steps:

1. Click on a burial in the selection list.

2. Open the Gravesites attribute table, and scroll to the gravesite you want to relate the burial to.

3. Copy the gravesite's GlobalID.

4. Paste the GlobalID into the selected burial's Parent GlobalID field.

5. Click Apply.

The gravesite is now related to the burial. Repeat this process as necessary for each of the burials that are associated with each gravesite.
```
### Remove join
### Update burial information
```
To further update burial information, complete the following steps:

1. Open the Burials attribute table.

2. Select the burial(s) you want to update.

3. In the Attributes pane, click on a burial in the selection list. Click on the group to update attributes for all selected burials.

4. Update the burial attributes.

5. Optionally, click on the Attachments tab for a burial record to add a photo(s).

6. Click Apply.

7. Repeat for each burial.

8. Save your edits.
```
## Owners
Load your owner information into the Owners table and update key attributes.
### Load owners
```
Use the Append tool to load your data into the table.

1. In the Input Datasets parameter, click the drop-down and choose the input dataset or click Browse and to go the input dataset.

2. In the Schema Type parameter, click the drop-down and select Use the Field Map to reconcile schema differences. Map the fields from the input dataset to the target dataset. 

Note: The Owners table will be joined to the Gravesites layer based on the Gravesite ID field in order to establish a relationship. Ensure that a matching Gravesite ID is populated for each gravesite and owner you intend to join before proceeding.
```
### Selecting owners
### Assign Gravesite IDs
```
To assign Gravesite IDs to owner records, complete the following steps:

1. Open the Owners attribute table. Select the owners you want to update.

Note: If the Attributes pane does not display below use the ArcGIS Pro Selection tools to select the owners to be assigned Gravesite IDs.

2. Update the Gravesite ID for each of the owners.

Note: The Owners table will be joined to the Gravesites layer based on the Gravesite ID field in order to establish a relationship. Ensure that a matching Gravesite ID is populated for each gravesite and owner you intend to join before proceeding.

3. Click Apply.
```
### Join gravesites and owners
To establish a relationship between gravesites and owners, join them based on the shared Gravesite ID field.

Note: The Gravesite ID field is used to join and establish a relationship between the Gravesites layer and the Owners table. To ensure a successful join,the Gravesite ID for a gravesite must match exactly with the Gravesite ID of the associated owners. If you have not done so already, return to the Gravesites task to assign a Gravesite ID to each gravesite.
### Establish a relationship
To establish a relationship between gravesites and owners, use the pre-populated Calculate Field tool to copy the Gravesites.globalid field from the Gravesites layer into the Parent GlobalID field of the Owners table.

Under Expression, in the list of fields, double-click the Gravesites.globalid field to add it to the calculation, then click Run.
### Select owners without Parent GlobalID
Owners that were not assigned a Parent GlobalID can be selected and assigned to a gravesite manually.

In the Select Layer by Attribute tool, set the Expression to where Parent GlobalID is null, then click Run.
### Relate gravesites and owners manually
```
To establish a relationship between a gravesite and owner manually, complete the following steps:

1. Click on a owner in the selection list.

2. Open the Gravesites attribute table, and scroll to the gravesite you want to relate the burial to.

3. Copy the gravesite's GlobalID.

4. Paste the GlobalID into the selected owner's Parent GlobalID field.

5. Click Apply.

The gravesite is now related to the owner. Repeat this process as necessary for each of the owners that are associated with each gravesite.
```
### Remove join
### Update owner information
```
To further update owner information, complete the following steps:

1. Open the Owners attribute table.

2. Select the owner(s) you want to update.

3. In the Attributes pane, click on a owner in the selection list. Click on the group to update attributes for all selected owners.

4. Update the owner attributes.

5. Click Apply.

6. Repeat for each owner.

7. Save your edits.
```
