**Python code for John Toth's masters project.  
University of Leeds. 2024-2026  
Programs in approximate order of use:**  

**GLANCE_1_filter_dataframe.ipynb**  
- Read all GLANCE data. From /Glance_data/*.parquet  
- Filter and edit data. Re-number classes.  
- Save edited file. To /Glance_data/*.parquet  

**GLANCE_2_filter_by_shapefile.ipynb**  
- Read edited GLANCE data. From /Glance_data/*.parquet  
- Read biome shapefiles. From /WWF_TEOW/*.shp  
- Plot global maps using matplotlib/GeoPandas.  
- Extract GLANCE points inside each biome shapefile  
- Plot extracted points using matplotlib/GeoPandas.   
- Save GLANCE points per biome; To /Glance_data/*.parquet  

**GLANCE_3_extract_patches.ipynb**  
- Read GLANCE points for each biome. From /Glance_data/*.parquet  
- or read random points for each biome per year. From /Inference_Points/*.parquet  
- Extract patch data from Sentinel-2 collection using geemap. One patch per sample/point.  
- Save GLANCE patch data to file; shape[no samples,10,5,5]; To /Patch_data/*.npy  
- Save GLANCE label data to file; shape[no samples,1]; To /Patch_data/*.npy  
- or save random patch data to file; shape[no samples,10,5,5]. To /Inference_Patches/*.npy  

**AlphaEarth_Extraction.ipynb**  
- Read GLANCE data. One file per biome. From /Glance_data/*.parquet  
- Extract AE embeddings using geemap.  
- Save embeddings to file; shape[no samples,64]; To /Pixel_data/*.npy  
- Save labels to file; shape[no samples,1]; To /Pixel_data/*.npy  

**AlphaEarth_Random_extraction.ipynb**  
- Read random sample locations. From /Inference_points/*.parquet  
- Extract AE embeddings from random locations using geemap.  
- Save embeddings to file; shape[no samples,64]; To /Inference_points/*.npy  

**Inference_Extract_Cube.ipynb**  
- Select points of interest (lat, lon).  
- Create bounding box 10 degrees x 10 degrees.    
- plot Sentinel image (or AE image) for box.  
- Convert point of interest to UTM metres easting and northing.  
- Create boundaing box 10 km x 10 km.  
- Plot image for box using geemap.  
- Export Sentinel-2 image (10 bands) or AE image (64 bands) as Geotiff to Google Drive.  

**Inference_Plots_Regional_landcover.ipynb**  
- Select Year, Region, Model  
- Read predicted class. From /Inference_Points/*.npy  
- Read points locations. From /Inference_Points/*.parquet  
- Merge locations with predicted class  
- Plot landcover points using matplotlib/GeoPandas.    
- Read predicted class from two years  
- Plot change map using matplotlib/GeoPandas.    

**Inference_Predict_Local_Landcover**  
- Select Region and Model  
- Read Sentinel or AE geotiff. From /Geotiffs/*.tiff  
- Plot Sentinel or AE image using matplotlib.  
- Define Pytorch model class for Patch_CNN or Alpha_FC.  
- Instantiate Pytorch model and load saved weights. From /Patch_models/*.pt or /Pixel_models/*.pt  
- Run inference on Sentinel or AE cube.  
- Save landcover map to file. To /Inference_Maps/*.npy  
- Plot Sentinel image plus landcover map side by side. Using matplot lib.  



