<div align="center">
<img src="../../logo.png" alt="Stellar pathways logo from logo.png" width="50%"/>
</div>

<br />

# Setup for the Light Curve Extraction Project

## 1. What is this Project?

This project, you will take uncalibrated science images of optical photometry (optical wavelength light images) of WASP-12 taken using a CCD camera. You'll learn how to do calibrations on these science images (biases, darks, and flats) and what each calibration represents physically. You will see the impacts these corrections have on your science images.

Then, you will identify WASP-12 and reference stars and perform *aperture photometry* in order to extract relative fluxes with `DAOStarFinder` detecting stars on your images. From that, you should be able to extract a light curve to see the transit of the Hot Jupiter WASP-12b in front of its host star WASP-12! 

## 2. Getting the Project Files

It is not helpful to clone the repo in most cases, because you'll be getting a lot more than you need. Instead, just navigate to the `Calibration.ipynb` notebook [here](https://github.com/RandomKiddo/StellarPathways/blob/master/src/ExoplanetTransitLightCurve/Calibration.ipynb) and click the download icon in the top right (near where it says "Raw"). Do the same for the `Light_Curve_Extraction.ipynb` file [here](https://github.com/RandomKiddo/StellarPathways/blob/master/src/ExoplanetTransitLightCurve/Light_Curve_Extraction.ipynb). 

Put these into some folder where they'll be safe. You'll be putting the data in there too.

You might want to download the images in the `img` directory too, and put them in a folder called `img`, because the notebooks might use these (otherwise they'll be blank).

## 3. Getting the Data

Make sure your data is stored in the same directory as wherever your project `.ipynb` notebook is located. 

The data is hosted [here](https://www.astro.louisville.edu/software/astroimagej/examples/) in the AstroImageJ University of Louisville web page. You can download `zip` or `tar.gz` files, the latter recommended for Linux and MacOS systems.

You want the `raw_biases`, `raw_darks`, `raw_flats`, and `uncalibrated_images`. You do ***NOT*** want the `calibrated_images` as that defeats the purpose of the first half of the project. This will require about ***4+ GB*** of free space on your device! 

Some Mac/Linux devices can natively unpack the `tar.gz` files, otherwise you can try:
```sh
tar xvf WASP-12b_example_uncalibrated_images.tar.gz
```
(or whatever `tar.gz` file you want to unpack). Again, make sure all of these are in the same directory level as your project notebook.

Alternatively, if you have `wget` installed, you can use a `wget` command to download the files into your current working directory via the command:
```sh
wget -r -np -nH --cut-dirs=3 -R "index.html*" https://www.astro.louisville.edu/software/astroimagej/examples/
```
This will download the calibrated images too, and will download both the `tar.gz` and `zip` files. You can just delete the unnecessary ones afterwards, or if you're savvy, you can download the individual files using `wget` if you know how to do that.

Once you have the compressed files and you extract them all, you should get folders with `.fits` files inside of them titled `biases`, `darks`, `flats`, and `uncalibrated`. Your file tree structure should look like:

```
project_folder/
├─ biases/
├─ darks/
├─ flats/
├─ uncalibrated/
├─ Calibration.ipynb
├─ Light_Curve_Extraction.ipynb
├─ img/
```
(all inside `project_folder`).

## 4. Setting up your Python/Conda

This project will not discuss how to actually set up Python or Conda. I recommend a fresh Conda environment for this, but that's not strictly required. Of course, other package managers/virtual environments would work as well. The main functionality you will need is the ability to run the environment in these Jupyter notebooks (this is easy with `ipykernel` and Conda; again, we will not go over this, but you should know how to do it or look it up otherwise). 

Your environment will need to have the following packages:
* `numpy`
* `matplotlib`
* `glob`
* `astropy`
* `tqdm`
* `photutils`
* `joblib`
* `scipy`
* `ipykernel` to create a Jupyter kernel with the environment, if using Conda/if needed.

The following should be available by default in your Python environment (unless you're using some really old Python 3 or Python 2 or older for some reason... please don't do that): 
* `os`
* `pathlib`
* `json`

I use Jupyter notebook in VS Code. You can use Anaconda or JupyterLab or anything else you'd like. The setup for whatever you're using is up to you (great learning experience if you've never done this because you will have to eventually!). 

*Note that these packages might have dependencies and those dependencies might depend on each other. That's why I like Conda for this, because it will manage and solve all of this for you, and you're less likely to get errors or package/dependency mismatch issues.*

For this project, I utilized an environment that worked with Python 3.12.12. 

___ 

Now you should be ready to go! 