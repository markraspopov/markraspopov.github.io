
---
layout: page
title: Wildfire Spread Prediction Using Deep Learning
description: Deep learning models for wildfire spread prediction and high-resolution fire perimeter estimation using satellite imagery.
img: assets/img/wildfire_prediction.png
importance: 2
category: work
related_publications: true
---

## Overview

Wildfires pose a growing threat to communities, public health, and the environment. Predicting how a fire will spread is important for helping first responders prepare, plan evacuations, and allocate resources.

I work on the $1.4 million NASA-funded Earth System Digital Twin for Wildfire Research Project, in collaboration with the City of Los Angeles, under the supervision of Dr. Mohammad Pourhomayoun at the AI and Data Science Research Lab at California State University, Los Angeles.

My research focuses on developing deep learning models that predict wildfire spread using environmental conditions and satellite imagery. The goal is to provide accurate predictions that can help first responders understand how fires may develop over time.

## Methodology

### Environmental Data and Traditional Models

I began by researching traditional atmospheric particle trajectory models, including HYSPLIT and HRRR, and exploring how they could be combined with machine learning for more accurate predictions.

I also investigated different environmental variables that influence wildfire behavior, including wind speed and direction, elevation, vegetation health, time of day, and day of year.

### ConvLSTM Wildfire Prediction

I developed a Convolutional Long Short-Term Memory (ConvLSTM) sequence-to-sequence model to predict wildfire spread over time.

The model was initially trained on a large simulated dataset containing multiple environmental channels, including:

- Active fire locations
- Elevation
- Wind speed and direction
- Vegetation health
- Time of day and day of year

The ConvLSTM architecture combines spatial feature extraction with temporal modeling, allowing the model to learn how wildfire patterns evolve across consecutive timesteps.

### Satellite Data Fine-Tuning

After developing the initial model, I fine-tuned it using data from historical wildfires collected from NASA's Visible Infrared Imaging Radiometer Suite (VIIRS) satellite.

However, the model achieved an F1 score of only 0.4 on this dataset. One major challenge was the difference in temporal resolution: the VIIRS data provided observations every 12 hours, which did not align well with the temporal resolution of the simulated training data.

To address this limitation, I transitioned to using Geostationary Operational Environmental Satellites (GOES), which provide hourly observations. Although GOES offers lower spatial resolution, its higher temporal resolution makes it more suitable for predicting wildfire progression over time.

### High-Resolution Fire Perimeter Upscaling

Since GOES imagery has relatively low spatial resolution, I began developing a separate model to transform low-resolution wildfire predictions into higher-resolution fire perimeter estimates.

The model takes 12 consecutive low-resolution active fire images representing the fire's progression, along with a high-resolution fire perimeter from the beginning of the prediction period.

It then attempts to estimate the high-resolution fire perimeter at a future timestep by adjusting the initial perimeter based on the predicted fire progression.

This approach separates wildfire prediction from spatial upscaling, allowing the prediction model to operate on hourly satellite data while producing more detailed visualizations.

## Results

### ConvLSTM Prediction Performance

The initial ConvLSTM model achieved an F1 score of **0.97** on the simulated dataset, outperforming the baseline approach described in the research paper on which the architecture was based.

The model successfully learned spatial and temporal wildfire patterns from multiple environmental variables.

<div class="row">
    <div class="col-sm-12 mt-3 mt-md-0">
        <img src="{{ '/assets/img/wildfire_convlstm_results.png' | relative_url }}" alt="ConvLSTM wildfire prediction results compared with ground truth" title="ConvLSTM wildfire prediction results" class="img-fluid rounded z-depth-1" style="max-width: 100%; height: auto;">
    </div>
</div>
<div class="caption">
    Predicted wildfire progression compared with ground-truth fire locations across consecutive timesteps.
</div>

### Real-World Satellite Data

Fine-tuning the model on historical VIIRS satellite observations resulted in an F1 score of 0.4. This highlighted the challenges of transferring models trained on simulated data to real-world satellite observations, particularly when their temporal resolutions differ.

Moving to hourly GOES observations provides a more suitable temporal resolution for continued model development.

### High-Resolution Upscaling

I also began developing a model to estimate high-resolution fire perimeters from low-resolution satellite observations.

The initial experiments showed that simply upscaling active fire images did not produce sufficiently accurate fire boundaries. The newer approach uses the initial high-resolution fire perimeter together with the predicted fire progression to estimate future boundaries.

<div class="row">
    <div class="col-sm-12 mt-3 mt-md-0">
        <img src="{{ '/assets/img/wildfire_upscaling.png' | relative_url }}" alt="Low-resolution wildfire input and predicted high-resolution fire perimeter compared with the actual perimeter" title="Wildfire perimeter upscaling" class="img-fluid rounded z-depth-1" style="max-width: 100%; height: auto;">
    </div>
</div>
<div class="caption">
    Comparison of low-resolution satellite input, predicted high-resolution fire perimeter, and actual high-resolution fire perimeter.
</div>

## Visualization Platform

In addition to developing predictive models, I worked on a visualization platform intended to help first responders explore wildfire progression.

I created a custom Web Map Tile Service (WMTS) that returns satellite imagery tiles based on a selected time, geographic position, and map zoom level. I integrated this service as a layer in NASA's Worldview visualization platform, allowing users to explore satellite imagery across different points in time.

This work provides a foundation for displaying wildfire predictions alongside existing satellite observations in an accessible geospatial interface.

## Future Work

I am continuing to develop the wildfire prediction and upscaling models, with the goal of producing more accurate high-resolution fire perimeter estimates.

Future work includes improving the integration of environmental variables such as wind and vegetation health into the upscaling model, addressing the differences between simulated and real-world satellite data, and improving the accuracy of predictions across different wildfire conditions.

Ultimately, I hope this research can contribute to tools that help first responders anticipate wildfire behavior, improve emergency planning, and protect communities from natural disasters.

## Source Code

The wildfire simulation and modeling code is available on GitHub:

[**GitHub Repository**](https://github.com/hrotovb001/WildfireSimulator)
