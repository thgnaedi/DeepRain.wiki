#How to train a forecasting network with this repository

## 1) collect necessary train Data
For this step the [DWD-Crawler](https://github.com/thgnaedi/DeepRain/tree/master/DWD_Crawler) is your friend.

First of all make sure all necessary python packages are available for the next steps. You can also use the conda env [collectData](https://github.com/thgnaedi/DeepRain/tree/master/env) from this repository and simply activate it.
Then you can run the crawler to collect some radar data (here for the year 2017). You can also use additional parameters to define the download location (see [here](https://github.com/thgnaedi/DeepRain/blob/master/DWD_Crawler/README.md)). This may take a while to download the archive files. After downloading the Files will be automatically uncompressed to the path given by -o. You can also make this to steps one after another by using parameters -d or -u.

```
python DWD_Crawler.py -m -y 2017 -o ~/somePath
```

## 2) Transform Radardata to Images

To transform the DWD-Files you can use the [DWDtoPngScript](https://github.com/thgnaedi/DeepRain/blob/master/Data/DWDtoPngScript.py). For a simple transformation just type the following line
```
python DWDtoPngScript.py -i ~/somePath -o ~/someTargetPath -v 2.55
```
the argument -i ~/somePath should be the same path wich you used for the DWD_Crawler with parameter -o, this is the location of the unpacked files. With -o you can set the target destination and -v 2.55 is necessary for the linear transformation. For additional Informations see the [Usage Reamde](https://github.com/thgnaedi/DeepRain/blob/master/Data/Readme.md) or for background information the [Wiki-Page](https://github.com/thgnaedi/DeepRain/wiki/Convert-radardata-to-pngs)

## 3) convert Images to Training-Data
To convert the images (png) to samples for the Network you can use the [simple_image_script.py](https://github.com/thgnaedi/DeepRain/blob/master/Data/simple_image_script.py). Here you can select how many time steps you want to feed into the network and how many time steps you want to predict. You can also select a area of interest for your testcase and rescale the images/arrays for the network if necessary.
A german example can be found in [this notebook](https://github.com/thgnaedi/DeepRain/blob/master/Data/Anwendung%20simple_image_script.ipynb) a simple english example can also be found in the __main__ section of the [simple_image_script.py](https://github.com/thgnaedi/DeepRain/blob/master/Data/simple_image_script.py). make sure you set up the right path to the previously unpacked images. All parameters are explained in the example, for a quick start you can let those parameters as they are (exept the path variable which is pointing to an invalid directory).

## 4) ToDo:
* select net-architecture
* setup training parameters
* start training
* evaluate the result