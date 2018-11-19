Welcome to the HERD_Analysis wiki!
Side Notes:
Installing geopandas on a Windows 10 os.

I was receiving a dll error when importing geopandas functionality.  I found a solution from  that involved unistalling geopandas, (gdal, fiona, pyproj etc).  Full information on the work through appears at: https://geoffboeing.com/2014/09/using-geopandas-windows/
(for your own online safety, please copy and paste this address into a browser instead of opening from the pane)

This involved using Visual Studio 2015 to get the FileGDB 1.5 solution working.  
For the record if I ever need this again:
1. open the sln file
2. select 'display' in the solution explorer
3. Project->Manage Nuget Packages
4. Search for OpenTK and install it.
5. Select 'samplesCSharp_VC2015' from the solution explorer
6. Build solution.
The output pane should show: something like:
========== Build All: 8 succeeded, 0 failed, 1 skipped ==========
