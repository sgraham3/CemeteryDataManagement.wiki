Getting started with the Cemetery Data Management QGIS Project.
## Understanding Cemetery Data Management
```
Cemetery Data Management can be used to organize foundational cemetery data in ArcGIS. This data can be loaded from existing source data or digitized from existing cemetery maps. 

Cemeteries are typically subdivided into a series of areas (for example, sections, blocks, lots, and gravesites). Burial and/or ownership information is commonly associated with a given gravesite. 

The solution uses five layers to represent the subdivisions of a cemetery:

- Cemeteries
- Sections
- Blocks
- Lots
- Gravesites

Related burial and ownership information is stored in two tables: 

- Burials
- Owners

The following task groups are organized to help you load existing source data or digitize cemetery data using hardcopy maps. 

- Create cemetery data will guide you through creating new data using existing hardcopy maps or related source information.

- Load cemetery data will guide you through loading existing GIS data into the layers provided.

- Load burial and ownership information will guide you through loading existing burial and ownership record information into the tables provided.

```
### Add cemeteries layer
```
The Cemetery Management solution includes a Cemeteries feature layer. This layer is used to store cemetery subdivisions and related burial and ownership information. 

Before creating or loading cemetery data, update the map data sources to use the Cemeteries feature layer deployed with your solution. 

To update the map data sources, complete the following steps:

1. In the Contents pane, right-click the Cemeteries layer and click Properties.

2. Select Source in the Layer Properties window.

3. Click Set Data Source.

4. Browse to and open the Cemeteries feature layer in your Portal's contents. Select Cemeteries.

5. Click OK.

6. Repeat the above steps for the remaining map layers and tables, sourcing each layer with the Cemeteries layer of the same name.

Note: Do not modify the layer or table names, as they will be used in subsequent tasks.
```
### Add reference layers (optional)
```
Existing aerial imagery, parcel, and CAD data may be useful when creating new cemetery data. Add these layers to the Cemetery Data Management map before creating cemetery data.

Hardcopy cemetery maps can also be georeferenced and used to automate cemetery data. If your organization has scanned historical cemetery maps, you can add them to the map and use QGIS's georeferencing tools to begin automating your cemetery data.

To georeference cemetery maps, complete the following steps:

1. On the Map tab, in the Layer section, click Add Data.

2. Browse to the raster dataset you want to georeference. Select it and click OK.

3. Select the raster dataset in the Contents pane.

4. On the Imagery tab, click Georeference.

5. Use the tools on the Georeference tab to create control points, to connect your raster data to known positions in the map.

6. Review the control points and the errors.

7. Save the georeferencing result, when you are satisfied with the alignment.

The georeferenced raster data can then be used in subsequent tasks to automate cemetery data.

Click here for more information on georeferencing in QGIS.
```
