The shared code allows you to create a simulated pH band based on Landsat inter annual composition for the summer period in the Pantanal of Nhecolândia region. When you run the code, you can see the Landsat multispectral composition used to extract pixel values on lakes, that were used to predict pH. The Landsat composition is shown below: 

![](https://www.dropbox.com/s/t8tkis2fzfpmjn9/Landsat_Composition_Nhecolandia.png?raw=1)

The in-situ pH values were collected in different field trips and cover a wide area of the Nhecolândia region. The code creates a chart showing the spectral values of each sampled lake. The values were used for the regression of the spectral bands by in-situ pH values. The image below illustrates the sampled lakes and the derived chart:

![](https://www.dropbox.com/s/5rpaiszpu54rlnr/Sampled_Lakes_In_Situ_pH.png?raw=1)

The spectral values from the above chart were used to predict pH by regression, considering each lake and the values collected in the field. The regression equation with the best prediction capacity, based on the validation dataset, was used to create a pH band with a 30m spatial resolution: The image below shows the simulated pH band at pixel scale (30m spatial resolution), created based on the genetic programming regression equation inserted in the code:  

![](https://www.dropbox.com/s/71zlm3swc7h0c3a/pH_Sythetic_Band_pixel_level.png?raw=1)

The pH band was used to estimate pH values within each lake of the Nhecolândia region. The pH for the entire lake’s area was estimated by considering the median value of each lake from the pH band. Thus, we were able to correlate pH with landscape features, such as topography, distance to drainage system, compacity, area and perimeter. The image below, shows the estimated pH for each lake of the Nhecolândia region: 

![](https://www.dropbox.com/s/4mnquoo2bk6qky5/pH_Sythetic_Band_lakes_level.png?raw=1)