# **RBF Interpolated Block Model**

This operator uses Radial Basis Function (RBF) interpolation to create a volumetric block model from spatial data points. The workflow integrates with Blender's georeferenced 3D environment, allowing users to visualize interpolated scalar fields efficiently.

![RBF Interpolated Block Model Example](https://github.com/user-attachments/assets/example_image_url)

---

## **Overview**

The **RBF Interpolated Block Model** feature enables users to:
- Select a collection containing objects with spatial data and custom properties.
- Define a bounding box object to set interpolation extents.
- Choose data properties (e.g., geochemical values) for interpolation.
- Customize grid resolution, interpolation functions, and normalization settings.
- Visualize results as a structured volumetric block model organized into collections.

### **Key Features**

1. **Collection-Based Input**  
   - Select objects from a chosen collection for interpolation.  
   - Extract spatial (`x`, `y`, `z`) and data (`d`) properties automatically.

2. **Bounding Box Extents**  
   - Define interpolation boundaries using a bounding box object.

3. **Grid Control**  
   - Set grid size to control model resolution.

4. **RBF Function Options**  
   - Choose from multiple RBF kernels: `multiquadric`, `inverse`, `gaussian`, `linear`, `cubic`, `quintic`, and `thin_plate`.

5. **Normalization and Outlier Control**  
   - Normalize scalar field values and manage outliers using the Interquartile Range (IQR).

6. **Dynamic Visualization**  
   - Generate a structured block model organized into 10 collections based on interpolated values.  
   - Apply color gradients derived from Matplotlib's `Spectral_r` colormap.

---

## **Input Data**

- **Collection:** Objects must have valid spatial (`x`, `y`, `z`) and numerical (`data_property`) properties.
- **Bounding Box:** A Blender object (e.g., cube) defines the model extents.
- **Data Property:** Select the numerical property for interpolation from the custom object properties.

### **Example Data Structure**
| Object Name | X       | Y       | Z       | Data Property |
|------------:|--------:|--------:|--------:|-------------:|
| Point_001   | 1.2     | 3.4     | 5.6     | 10.5         |
| Point_002   | 2.3     | 4.5     | 6.7     | 12.7         |

---

## **Step-by-Step Guide**

### **1. Select Input Collection**
- Go to the **GeoModeller Panel → RBF Interpolated Block Model**.
- Use the `Choose Collection` dropdown to select your data collection.

### **2. Set Bounding Box**
- Create a cube object in the scene.
- Position and scale it to enclose the area of interest.
- Select this cube in the `Bounding Box Object` dropdown.

### **3. Choose Data Property**
- Select a numerical property (e.g., `Zn_ppm`, `Au_ppm`) from the `Data Property` dropdown.

### **4. Configure Grid and Interpolation**
- Set `Grid Size` to control interpolation resolution (higher values = finer grid).
- Choose an RBF kernel from the `RBF Function` menu.
- Adjust `Epsilon Value` or leave it to auto-calculate average point distance.

### **5. Enable Normalization (Optional)**
- Check `Normalize Colormap` to scale values based on IQR.
- Adjust `IQR Scaling Factor` if needed.

### **6. Generate the Block Model**
- Click **Generate Block Model** to run the interpolation and visualization process.

---

## **Visualization and Output**

- **Structured Collections:** Blocks are grouped into 10 collections based on scalar field value ranges.
- **Object Properties:** Each block retains spatial (`x`, `y`, `z`) and interpolated value (`d`) data.
- **Color Mapping:** Colors are assigned dynamically using `Spectral_r` colormap.

---

## **Notes and Limitations**

- **Grid Size vs. Performance:** Larger grid sizes significantly increase processing time.
- **Outlier Handling:** Use IQR normalization to minimize the impact of extreme values.
- **Bounding Box Validity:** Ensure all data points lie within the bounding box extents.
- **Console Feedback:** Monitor progress and error messages in Blender's Console (`Window → Toggle System Console`).

---

## **Tips for Efficient Modeling**

1. **Data Validation:** Ensure selected objects have consistent spatial and data properties.
2. **Bounding Box Adjustment:** Keep extents tightly bound to the region of interest.
3. **Grid Optimization:** Start with a lower grid size for testing, then increase resolution.
4. **Batch Processing:** Use Blender's `Batch Rename` tool to streamline object naming conventions.

---

For more advanced details about RBF interpolation, refer to the [Scipy Documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.Rbf.html).


