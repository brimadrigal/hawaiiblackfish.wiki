
![soundscapes final](https://user-images.githubusercontent.com/122486328/213345561-5d116f6b-e2f7-47ec-a571-8fa2e7afa37d.png)

# Background
The purpose of this project is to develop a method to detect and classify two Hawaiian resident odontocete species (false killer whales and short-finned pilot whales) from autonomous moored recorders. 

**Dataset Overview**

![spreadsheet](https://user-images.githubusercontent.com/122486328/213350720-6c1d4892-bcfb-441e-9828-5b6ec7589eca.PNG)


## Step 1 - Run PAMGuard Detector

Run detector in PAMGuard using the (_HIblackfish_2022_48kHz.psfx_) file. The settings are ready to run for SanctSound moored deployments sampling at 48 kHz however you will need to change the following settings each time to run a new deployment:

1. Binary storage location
2. Database Selection
3. Sound Acquisition location 
4. Hydrophone array settings (will need to input specific deployment information - refer to step 6 & 7 in the protocol below)

If you are running consecutive 15 day chunks of a long deployment, you only have to change: Sound Acquisition location (will change for each subfolder of files containing a different 15 day chunk of data)

Refer to the [Quick and Easy protocol](https://github.com/brimadrigal/hawaiiblackfish/blob/main/PAMGuardProcess_Quick%26Easy_Protocol_Madrigal.docx) for step-by-step instructions.
For the full list of settings, refer to the full protocol [HERE](https://github.com/brimadrigal/hawaiiblackfish/blob/main/PAMGuardDetector_Protocol_Madrigal.docx). 

## Step 2 - Extract events in PAMGuard Viewer Mode

1. Open PAMGuard Viewer Mode to manually analyze detections. 
2. Import audio so you can view spectrograms. Settings > Sound Acquisition. Check "Use offline files" box. Browse and find location of audio, Click OK.
3. Open "Spectrogram" tab and if you don't see the spectrogram right away (click on blue right arrows in the lower right hand corner) and it will usually start working if it is delayed. Increase time window to 1 minute (using up/down arrows in lower right hand corner). Make sure this is consistent with the Click Detector. Click on "Click Detector" tab, increase time to 1 minute (using up/down arrows in lower right hand corner). [If the time windows don't match, they won't synchronize and move together.] Before proceeding, confirm that date/time in the upper left hand corner is the same for each tab.
4. Open the  "Data Map" tab. Minimize all panels except for 3 panels: Click Detector - Clicks, Whistle and Moan Detector - Contours and Burst pulse - Contours. Confirm the scale in the upper right hand corner is set to 20 pixels/hour.
5. Now you are ready to manually review! 
*Record start and end times of each "species" encounter based on the **Whistle & Moan Detector panel**. Blackfish can be distinguished from delphinid from their frequency difference (image below)

![DetectorExample](https://user-images.githubusercontent.com/122486328/217707127-bc580b89-17da-4557-b6b5-49bc35e35217.png)

"Species" encounters can be divided in the following categories:

* B_blackfish
* D_delphinid
* M_novaeangliae
* S_sonar
* MB_humpbackblackfish
* MD_humpbackdelphinid
* BS_blackfishsonar
* MS_humpbacksonar
* MDS_humpbackdelphinidsonar

6. Input times into a CSV file. Format must match example template (5 columns: start, end, species, id, sr, dB). All times are in UTC. Refer to the [Quick and Easy Protocol (https://github.com/brimadrigal/hawaiiblackfish/blob/main/PAMGuardProcess_Quick%26Easy_Protocol_Madrigal.docx) 
7. Save csv name as deployment_"Events"_"blackfish" [e.g., HI04_02_Events_blackfish.csv]
8. Create a csv file version that has 3 hour or less bins so PAMpal can process. Rename to: deployment_"Events"_"blackfish_3hr". [e.g., HI04_02_Events_blackfish_3hr]. Edit the "Event" column of the csv file - since the event duration [end times - start time] must be <3 hours to be processed properly, if an event is split into two denote using an alphanumerical format. e.g. 1a, 1b - both in event 1 but the duration is split between part a and part b. This will be the final file input into the PAMpal code. 

![table_example](https://user-images.githubusercontent.com/122486328/217706834-d74f7964-aed4-49a9-83f3-257028a32c25.PNG)

## Step 3 - PAMpal (Data Packaging/Plotting of Detections)
Open the R project **_Analysis.Rproj_** for Template Code
[Location: DISSERTATION > CHAP 3 > Analysis]

**Code Workflow**

_**STEP 3A.**_
Open **_00_create_acoustic_study.R_** [There is an individual version for each deployment in the PAMpal folder in the corresponding deployment folder on the specific site hard drive.]
For a new deployment - modify location of data (dB), location of binaries (bin), and location of csv file with events (events). Edit the final line of code to rename output variable to match site/deployment and change the id value to site/deployment. Rename each R file with "_deployment" at the end [e.g. 00_create_acoustic_study_HI04_02.R]

Once you have run the code and have your data file, save as a workspace (RData file) so you can open it easily and quickly since it takes approx. 6 hours to recreate because there are so many detections (millions of detections in a single deployment). For Kauai HI04_02 test deployment, open **_Datafile_odontoceteonly_2.16.23.RData_** which includes both an acoustic study for the blackfish/delphinid (data) and the melon-headed whale data (data_peps). **_00_create_acoustic_study_pepsonly.R_** can be used to extract peps data only. Name .RData file as "Data"_deployment_"Date created" [e.g. Data_HI04_02_2.16.23.RData]

_**STEP 3B.**_
Open **_01_analyze_clicks_acoustic_study.R_** to run click data and make plots with click data.
Open **_02_analyze_whistles_acoustic_study.R_** to run whistle data and make plots with whistle data.

The **_03_PCA_analysis.R_** script allows you to run a Principle Component Analysis (PCA) to assess relationships between variables.

## Step 4 - BANTER (Bio-Acoustic eveNT classifiER)
Open **_04_BANTER.R_** to run classifier. Will be using data S4 variable created in step 3 using **_00_create_acoustic_study.R_** code

Need atleast 2 events in each category to classify
