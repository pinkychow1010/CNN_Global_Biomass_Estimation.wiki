# Data Sources

For the CNN experiments, GEDI and Sentinel-2 are the core inputs for the model. Other ancillary datasets include WTE, ESA World Cover, and Cop-DEM elevation model.

![image](https://github.com/user-attachments/assets/6a2137f9-32aa-43b3-b11f-df62ba8bbaa6)

# Training Samples

Over 2 millions training image patches are utilized for training, with independent datasets for validation and testing. The samples are not evenly distributed due to the varying availability of input data points.

![image](https://github.com/user-attachments/assets/eb78eb7c-970f-4009-8536-c21014144d04)

![image](https://github.com/user-attachments/assets/30b577c8-ac59-44a6-b126-c2a6b3006ebb)

# Experiment Design

Multiple experiments are performed to examine the best set up for the biomass prediction model.

![image](https://github.com/user-attachments/assets/8e2df66c-005b-4f64-b3f5-8f28d25d08b1)

# Base Model

The model architecture for the CNN experiments (except the implementation of Monte Carlo dropout in one experiment).

![image](https://github.com/user-attachments/assets/8e1daac7-0f9b-4b4f-9e98-56f343d0c61e)

# Data Augmentation

Data augmentation used to improve generalization.

![image](https://github.com/user-attachments/assets/3798e006-0cec-43ad-b054-68f234f6353a)

# Results

The comparison of performance metrics among experiments. Geographical bias and saturation issues are observed in varying degrees among all experiments. This could be due to saturation of spectral signals in Sentinel-2, as well as bias in data samples.

![image](https://github.com/user-attachments/assets/32f14407-005e-48f0-b058-da780819685e)

![image](https://github.com/user-attachments/assets/fc73fb7c-4390-48ce-9969-f0052c921fbf)

