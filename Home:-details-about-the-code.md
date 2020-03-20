The shared code allows you to create a simulated pH band based on Landsat inter annual composition for the summer period in the Pantanal of Nhecolândia region. When you run the code, you can see the Landsat multispectral composition used to extract pixel values on lakes, that were used to predict pH. The Landsat composition is shown below: 

![](https://www.dropbox.com/s/t8tkis2fzfpmjn9/Landsat_Composition_Nhecolandia.png?raw=1)

The in-situ pH values were collected in different field trips and covers a wide area of the Nhecolândia region. The code creates a chart showing the spectral values of each sampled lake, that are used later for the regression of spectral bands by in-situ pH values. The below figure illustrates the sampled lakes and the derived chart:

![](https://www.dropbox.com/s/5rpaiszpu54rlnr/Sampled_Lakes_In_Situ_pH.png?raw=1)

The spectral values from the above chart were used to predict pH by regression, considering each lake and the values collected in the field. The regression equation with the best prediction capability, based on the validation dataset, was used to create a pH band with a 30m spatial resolution. 

![](https://www.dropbox.com/s/2fuk6adcdihu0zc/pH_Sythetic_Band_pixel_level.png?raw=1)