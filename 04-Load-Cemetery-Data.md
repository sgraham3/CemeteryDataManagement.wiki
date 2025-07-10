# Load-Cemetery-Data
Loading existing GIS data into the layers provided.
### Cemeteries
Load your cemeteries into the Cemeteries layer and update key attributes.
### Load cemeteries
```
Use the Append tool to load your data into the feature layer.

1. In the Input Datasets parameter, click the drop-down and choose the input dataset or click Browse and to go the input dataset.

2. In the Field Matching Type parameter, click the drop-down and select Use the Field Map to reconcile schema differences. Map the fields from the input dataset to the target dataset. 
```
### Update cemetery attributes
```
To update cemetery attributes, complete the following steps:

1. Select the cemeteries you want to update.

2. In the Attributes pane, click on a cemetery in the selection list. Select the cemetery group to update attributes for all selected cemeteries.

3. Update the attributes for the cemetery.

4. Optionally, click on the Attachments tab for a cemetery to add a photo(s).

5. Click Apply.

6. Repeat for each cemetery.

7. Save your edits.
```

### Sections
Load your sections into the Sections layer and update key attributes.
### Load sections
```
Use the Append tool to load your data into the feature layer.

1. In the Input Datasets parameter, click the drop-down and choose the input dataset or click Browse and to go the input dataset.

2. In the Field Matching Type parameter, click the drop-down and select Use the Field Map to reconcile schema differences. Map the fields from the input dataset to the target dataset. 
```
### Assign section IDs
```
If your existing cemetery data does not have a unique ID, the Sequential Numbering tool can be used to assign a sequential ID to an area.

To assign sequential section IDs, complete the following steps:

1. Optionally, in the Format text box, modify the format to which you want your attributes to conform.

2. In the Start value text box, type the first attribute value in the sequence (e.g., 1).

3. In the Increment text box, type the number by which each value in the sequence is incremented (e.g., 1).

4. Starting with the first section you want to increment from, draw a line across the sections. Click and drag the line across the features you want to edit.

5. Click the map to end the line and stop sketching. To finish the sketch, double-click or right-click and select Finish Sketch (F2).

6. Save your edits.
```
### Update section attributes
```
To update section attributes, complete the following steps:

1. Select the sections you want to update.

2. In the Attributes pane, click on a section in the selection list. Select the section group to update attributes for all selected sections.

3. Update the attributes for the section.

4. Click Apply.

5. Repeat for each section.

6. Save your edits.

```
### Blocks
Load your blocks into the Blocks layer and update key attributes.
### Load blocks
```
Blocks are typically subdivisions of sections within a cemetery.

Use the Append tool to load your data into the feature layer.

1. In the Input Datasets parameter, click the drop-down and choose the input dataset or click Browse and to go the input dataset.

2. In the Field Matching Type parameter, click the drop-down and select Use the Field Map to reconcile schema differences. Map the fields from the input dataset to the target dataset. 
```
### Assign block IDs
```
If your existing cemetery data does not have a unique ID, the Sequential Numbering tool can be used to assign a sequential ID to an area.

To assign sequential block IDs, complete the following steps:

1. Optionally, in the Format text box, modify the format to which you want your attributes to conform.

2. In the Start value text box, type the first attribute value in the sequence (e.g., 1).

3. In the Increment text box, type the number by which each value in the sequence is incremented (e.g., 1).

4. Starting with the first block you want to increment from, draw a line across the blocks. Click and drag the line across the blocks you want to number.

5. Click the map to end the line and stop sketching. To finish the sketch, double-click or right-click and select Finish Sketch (F2).

6. Save your edits.
```
### Update block attributes
```
To update block attributes, complete the following steps:

1. Select the blocks you want to update.

2. In the Attributes pane, click on a block in the selection list. Select the block group to update attributes for all selected blocks.

3. Update the attributes for the block.

4. Click Apply.

5. Repeat for each section.

6. Save your edits.
```

### Lots
Load your lots into the Lots layer and update key attributes.
### Load lots
```
Lots are typically subdivisions of blocks within a cemetery.

Use the Append tool to load your data into the feature layer.

1. In the Input Datasets parameter, click the drop-down and choose the input dataset or click Browse and to go the input dataset.

2. In the Field Matching Type parameter, click the drop-down and select Use the Field Map to reconcile schema differences. Map the fields from the input dataset to the target dataset. 
```
### Assign lot IDs
```
If your existing cemetery data does not have a unique ID, the Sequential Numbering tool can be used to assign a sequential ID to an area.

To assign sequential lot IDs, complete the following steps:

1. Optionally, in the Format text box, modify the format to which you want your attributes to conform.

2. In the Start value text box, type the first attribute value in the sequence (e.g., 1).

3. In the Increment text box, type the number by which each value in the sequence is incremented (e.g., 1).

4. Starting with the first lot you want to increment from, draw a line across the lots. Click and drag the line across the lots you want to number.

5. Click the map to end the line and stop sketching. To finish the sketch, double-click or right-click and select Finish Sketch (F2).

6. Save your edits.
```
### Update lot attributes
```
To update lot attributes, complete the following steps:

1. Select the lots you want to update.

2. In the Attributes pane, click on a lot in the selection list. Select the lot group to update attributes for all selected blocks.

3. Update the attributes for the lot.

4. Click Apply.

5. Repeat for each section.

6. Save your edits.
```

### Gravesites
Load your gravesites into the Gravesites layer and update key attributes.
### Load gravesites
```
Lots are typically split up into individual gravesites.

Use the Append tool to load your data into the feature layer.

1. In the Input Datasets parameter, click the drop-down and choose the input dataset or click Browse and to go the input dataset.

2. In the Field Matching Type parameter, click the drop-down and select Use the Field Map to reconcile schema differences. Map the fields from the input dataset to the target dataset. 
```
### Assign grave IDs
```
If your existing cemetery data does not have a unique ID, the Sequential Numbering tool can be used to assign a sequential ID to an area.

To assign sequential grave IDs, complete the following steps:

1. Optionally, in the Format text box, modify the format to which you want your attributes to conform.

2. In the Start value text box, type the first attribute value in the sequence (e.g., 1).

3. In the Increment text box, type the number by which each value in the sequence is incremented (e.g., 1).

4. Starting with the first grave you want to increment from, draw a line across the lots. Click and drag the line across the graves you want to number.

5. Click the map to end the line and stop sketching. To finish the sketch, double-click or right-click and select Finish Sketch (F2).

Note: The gravesites will not be labeled after running the sequential numbering tool. To confirm the numbering was successful, open the Gravesites attribute table.

6. Save your edits.
```
### Calculate unique gravesite IDs
```
The gravesite ID is a unique identifier for an individual gravesite. By default, the gravesite ID sequence used is:

{Facility ID}-{Section ID}-{Block ID}-{Lot ID}-{Grave ID}

To calculate and assign gravesite IDs, complete the following steps:

1. Select the gravesites you want to assign IDs for

2. Optionally, modify the default Arcade expression for the gravesite ID sequence.

3. Click Run.
```

### Update gravesite attributes
```
To update the gravesite attributes, complete the following steps:

1. Select the gravesite(s) you want to update.

2. In the Attributes pane, click on a gravesite in the selection list. Click on the group to update attributes for all selected gravesites.

3. Update the gravesite attributes. Gravesites are symbolized by their Status.

4. Optionally, click on the Attachments tab for a gravesite to add a photo(s).

5. Click Apply.

6. Repeat for each gravesite.

7. Save your edits.
```