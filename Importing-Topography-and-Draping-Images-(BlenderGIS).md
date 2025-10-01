For detailed documentation on BlenderGIS, Please refer to the github page here: https://github.com/domlysz/BlenderGIS

This work flow example will go through how to set up topography and use georeferenced images from GIS software (QGIS used here) at the project scale. I recommend starting with this step before using the BlenderGeoModeller add-on so that the scene georeferencing is all set up. 

# **Exporting Data From QGIS**

**1.** Import a digital elevation model (DEM) file into QGIS. You can find free DEM data (3DEP) using the USGS TNM Download page here: https://apps.nationalmap.gov/downloader/

**2.** With the DEM loaded into QGIS, export it so that it is clipped to your project scale and exported as the same projected coordinate system as your drilling data/point data ect.. you can do this by going to export → save as → geoTIFF and make sure to **clip to map canvas extent** and select the **correct CRS**

**3.** Any georeferenced TIFFs can be draped on the topography. To export a georeferenced TIFF in QGIS you can either go to Edit → export map as image → save as TIFF and clip again to map canvas extent, or create a map in the print composer and save as TIFF. 

https://github.com/user-attachments/assets/60733663-e830-4dd2-b26d-bf60ced3251a

# **Import into Blender Using the BlenderGIS add on**

**1.** With the BlenderGIS add on installed, navigate to the GIS button in the upper horizontal tool bar (make sure your in object mode), select Import → Georeferenced Raster. This will open your file browser.

**2.** Select the .tif file, and on the right hand side of the window select → mode: `DEM as Displacement Texture`, subdivision: `subsurf`, check box for smooth relief, and set up your scene georeferencing (make sure to match the CRS of your drill hole or point data). Click `Import Georaster`.

**3.** The topography will display as a single mesh object. The object has two modifiers (UV map and displacement texture) so you will need to right click on the object → convert to mesh in order to make the modifiers permanent and see the wire frame. 

**4.** To drape a raster image on your topography, select Import → Georeferenced Raster, on the right hand side of the window select → mode: `Basemap on Mesh`, set objects to the DEM object, and ensure your scene georeferencing matches your DEM CRS. Click `Import Georaster`. 

**5.** You can continue to add draped rasters, but note they will get stored in the `Active Materials Index`and will not automatically update in the viewport. You will need to select the topography mesh object, tab to go into `Edit Mode`, hit `A` to select all vertices, and navigate to `Material Properties`. Here you will find the `Active Materials Index` and can switch between rasters by clicking `Assign`.  

https://github.com/user-attachments/assets/81a18847-50c3-40ba-8620-b3240c33a0c2

A few things have now happened, which makes this an important starting step before using the BlenderGeoModeller add-on:
1) Your blender scene now exists in georeferenced space centered on blender origin. To check your scene georeferencing, you can go to the `Scene Properties` (little cone icon) and expand the `Custom Properties` dropdown.
2) Your 3D view `Clip Start` and `Clip end` have automatically been adjusted based on the size of your DEM. This is important because Blender will often set a small `Clip End` by default, which will clip almost everything out of scene when working with scale of a DEM. To adjust the `Clip Start` and `Clip end` go to `View` tab in the N menu and expand the `View` dropdown.
3) You can verify things are being imported in the right place by using the `Geo-coordinates` tool. Go to the `View` tab in the N menu and expand the Geoscene dropdown. Click and `Geo-coordinates` and move the mouse around. Your mouse movement will dynamically update the coordinates being displayed in the upper left hand corner of the 3D viewport.  
4) Any objects created in blender (drill hole traces, geo models ect) can now be exported as a shapefile. 

