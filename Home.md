Welcome to the _CoFFee_ wiki! Here are some tutorials and help pages to use _CoFFee_. 

Before you read these, some **important notes**: 
* These pages assume that you have successfully installed _CoFFee_ on your machine. For help on downloading and installing _CoFFee_, see the code's [README file](https://github.com/alexschimel/CoFFee/blob/master/README.md). 
* The processing of acoustic data in _CoFFee_ is often highly simplified. For example, (to date) it does not account for vessel motion (roll, pitch, heave), it does not re-raybend the soundings, and it does not radiometrically correct the backscatter data. It is also not optimised for speed. In other words, it does not process data to the level of quality and speed of a professional hydrographic software. If you need professional results, you will need professional software. As detailed in the code's [LICENSE file](https://github.com/alexschimel/CoFFee/blob/master/LICENSE), the authors are not liable for any issues arising from using this software. 
* _CoFFee_ is under active development so this wiki may lag behind the development of the toolbox itself. See the date and version validity at the bottom of each page, and contact [the authors](https://github.com/alexschimel/CoFFee?tab=readme-ov-file#authors) if anything does not work or is inaccurate.

# 1. Converting raw data

## Tutorials

[1.1. Convert a file to access bathymetry and backscatter](https://github.com/alexschimel/CoFFee/wiki/1.1.-Convert-a-file-to-access-bathymetry-and-backscatter)

[1.2. Convert a file to access water‐column data](https://github.com/alexschimel/CoFFee/wiki/1.2.-Convert-a-file-to-access-water%E2%80%90column-data)

[1.3. Batch conversion](https://github.com/alexschimel/CoFFee/wiki/1.3.-Batch-conversion)

## Help

[1.4. Converted data format](https://github.com/alexschimel/CoFFee/wiki/1.4.-Converted-data-format)

[1.5. CFF_convert_raw_files](https://github.com/alexschimel/CoFFee/wiki/1.5.-CFF_convert_raw_files)

[1.6. Low‐level conversion functions](https://github.com/alexschimel/CoFFee/wiki/1.6.-Low%E2%80%90level-conversion-functions)

# 2. Georeferencing

## Tutorials
[2.1. Georeference seafloor data](https://github.com/alexschimel/CoFFee/wiki/2.1.-Georeference-seafloor-data)

[2.2. Georeference water‐column data](https://github.com/alexschimel/CoFFee/wiki/2.2.-Georeference-water%E2%80%90column-data)

## Help
* about CFF_compute_ping_navigation_v2 (to do)
* about CFF_georeference_bottom_detect (to do)

# 3. Gridding and mosaicking

## Tutorials
* 3.1. Gridding seafloor data (to do)
* 3.2. Gridding water-column data (to do)
* 3.3. Mosaicking several grids (to do)

# 4. Processing seafloor data

## Tutorials
* 4.1. Angular response?
* 4.2. Differencing DEMs?

# 5. Water-column data processing 

## Tutorials
* 5.1. Bottom filtering (to do)
* 5.2. WCD specular filter (to do)
* 5.3. WCD radiometric correction  (to do)
* 5.4. WCD stacking (range, depth, fan) (to do)
* 5.5. WCD vertical echo-integration (to do)
 
# 6. Other

## Tutorials
* 6.1. Extract and list parameters (Kopp)?
