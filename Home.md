
![soundscapes final](https://user-images.githubusercontent.com/122486328/213345561-5d116f6b-e2f7-47ec-a571-8fa2e7afa37d.png)

# Background
The purpose of this project is to develop a method to detect and classify two Hawaiian resident odontocete species (false killer whales and short-finned pilot whales) from autonomous moored recorders. 

**Dataset Overview**

![spreadsheet](https://user-images.githubusercontent.com/122486328/213350720-6c1d4892-bcfb-441e-9828-5b6ec7589eca.PNG)


## Step 1 - Run Detector

Run detector in PAMGuard using the (HIblackfish_2022_48kHz.psfx) file. The settings are ready to run for SanctSound moored deployments however you will need to change the following settings:
1. Binary storage location
2. Database Selection
3. Sound Acquisition location (will need to input specific deployment information - refer to step 6 & 7 in the protocol below)

Refer to the [protocol](https://github.com/brimadrigal/hawaiiblackfish/blob/main/PAMGuardProcess_Quick%26Easy_Protocol_Madrigal.docx) for step-by-step instructions.
For the full list of settings, refer to the full protocol [HERE](https://github.com/brimadrigal/hawaiiblackfish/blob/main/PAMGuardDetector_Protocol_Madrigal.docx).


## Step 2 - PAMpal (Data Packaging/Plotting of Detections)
Open the R project Analysis.Rproj
[Location: DISSERTATION > CHAP 3 > Analysis]

### Code Order

#### Code Order
##### Code Order