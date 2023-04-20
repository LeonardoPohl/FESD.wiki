*Note to future self*. Hi Leo, I hope you are doing well. I am currently writing this so you have an easier job once you're presumably in Australia. First and foremost, How was it? I am really curious if everything will be alright. I hope that you read this only in Australia or in Singapore to work on it on the flight. I hope there weren't any major fights between you and Maria. 

Love and support Maria with all your heart, she was extremely supportive and gave up a lot of things for you to come this far. Dont ever forget that. <3

Due to the break I am writing a quick introduction so you can continue working as smoothly as possible. Hopefully you will still have your laptop and everything on it is still working. 

Please read everything carefully. Some of the things you might remember but some you might think you remember but you don't actually and then you start messing things up. It only takes like 5 minutes so just do it, remember, rather spend a day finding a pre-build solution rather than a month implementing it yourself.

# Detailed todo list

- Label data
  - [x] Move data to computer in malta (optional, but would make things faster, the laptop should have pytorch cpu installed)
- Create statistics for dataset
  - [x] Error distribution
  - [x] Error distribution by difficulty
- Train Model (see the notebook)
  - [ ] *Very Important!!!!* - Change the loss function
    - Current loss function is Cross Entropy loss
    - CEL (I guess) is good and all for single object classification but we have 20 different objects
    1. Split the Result tensor into 20 chunks (see dataset class gt2err function for splitting)
    2. Calculate loss for each object
    3. Add them together or backwards them individually (they are the same)
  - [ ] Edit the code to keep track of the progress of training, right now it prints every epoch into the same graph and its ugly, maybe only print one per epoch. (printing is done using tensor board, in the first cell of the notebook you will see a button to run tensorboard press it and you will see, if not then I also dont know, just google it I guess.)
  - [ ] When I tried it last evaluation ran into issues, try adding `with torch.no_grad()` to the thing, it should prevent stuff from being loaded somewhere, maybe also dont load the tensors to cuda by removing `.cuda()`
  - [ ] Create figures for training progress
  - [ ] Create figures for tests
- Writing
  - *Important* The goal is to find scientific support for contribution
  - Keep it 'mean and lean', the text length doesnt matter to Erwin
  - Abstract 
    - [ ] Should contain contribution
    - [ ] First write about why HPE important
    - [ ] Then mention its challenges and what to do about it
  - Introduction
    - [ ] Rewrite introduction to be less about HPE and more about annomaly detection
    - [ ] Apply Vinis comments they are great
    - [ ] Find papers about annomaly detection
    - [ ] Related Work section
    - [ ] Write Fundamentals Section
      - Error Metrics & Loss function
      - Depth Cameras (maybe)
      - Pointcloud
      - Pose visualisation (regard Vinis comments)
  - The rest should have comments and remember keep it short and concise

# What the fuck is that data

The recordings are stored in multiple different files. First there is the metadata json (best look at it), I dont think youll need to actually understand it anymore. Dont write about it its not important. Then each frame is stored as a binary file (i.e. only bytes are stored, so none of that unicode bullshit that makes it slow to read and write (I hate myself for not thinking of it earlier). Here again probably not important you already implemented the necessary read and write functions in py an cpp. Then the skeleton thingy. You decided (with maria as the main smart person suggesting it) to sample only every 10th frame (resulting in 30 frames per 300 recorded frames). If you want to label more data for whatever reason, you can change it to either 2 or 5 frames so that you can still use the labeled frames.

# What to look out for

- If there is still labeling to do. If the image turns black close the window and restart it. It could happen that the skeleton data gets corrupted.

# What was changed after you moved to your laptop

To get a fully working version of the code some things have to change. You disabled stream depth in the point cloud cpp file because it kept breaking and you didn't want to bother with a fix. So you probably wont see a pointcloud.

- The laptop doesnt have nuitrack installed so that doesnt work, but you dont have any cameras anyways so whoopie I guess.
- The laptop doesnt have cuda cores so openpose doesn't work, the line in the CameraHandler cpp file initialisation function is commented out.

# How To setup the code

You're here because you somehow can't run the program anymore and cant figure out why. Your best choice is just to redo the code (as in clone the repository again not re-code everything). 

## FESD Data

- There are 4 zip files which are important.
  1. dlls.rar - Extract in bin folder once build for the first time
  2. third-party.rar - Extract in third-party dir
  3. recordings.rar - Find a dir somewhere and change the directory in `src/utils/consts.h`
  4. package.rar - for some reason you need to replace the package folder in the root dir of FESDData
- VCPKG
  1. Pull vcpkg
  2. Follow installation (run the bat file in the main dir of vcpkg)
  3. run vcpkg integrate install
  4. (Sometimes Visual Studio does not recognise vcpkg, in that case copy the `FESDData.vcxproj` from malta pc if possible, if not youll figure it out somehow

## FESD Model

- Create venv `python -m venv .env`
- Requitements `pip install -r requirements.txt`
  - Sometimes it fails, just try to fix the errors until everything is installed
- Select environment in jupyter notebook