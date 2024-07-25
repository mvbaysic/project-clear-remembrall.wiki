Welcome to the project-clear-remembrall wiki!

To add new images, follow these steps:
1. Rename chosen image to the generic title following the format "Image##" where ## is a 2 digit number that matches it's place in the sequence of all the photos found in the GitHub repository. For example, the last image in the collection during the game's first release was 25. It's filename was "Image25".
1. Go to the GitHub repository and navigate to the "Tile Img" folder in "Images"
1. Upload or copy and paste the new image along with the other images and double check the filename such that it matches the format of the existing image filenames already there.
1. Open the "gameScript.js" file and find the list of "var imgs" in line 1. Then, go to the end of line 1 and add the new image/s filename/s at the end of the list, in order of its numerical sequence. Please make sure to include the images' file type in quotes. Match the format of the other items in the list (Note: To find out what the file type of the image is, open the folder where the Tile Img files are and look at the part of the file name that comes after the period. Usually, you'd find .jpg, .jpeg, or .png). You may either copy and paste the file name/s as you see in the folders on the list or type them out manually on to gameScript.js

-----

To add new narrations for new images, follow these steps:
1. Rename audio recording file to the generic title following the format "narration##" where ## is a 2 digit number that matches it's place in the sequence of all the audio recordings found in the GitHub repository. 
1. As an extra note, please make sure that the number of the image you want the audio recording to play over matches or is the same number. For example, if the image you want to play the audio recording over is "Image01.jpg", the narration for it should be named "narration01".
1. Go to the GitHub repository and navigate to the "Narrations" folder in "Sounds"
1. Upload or copy and paste the new audio recording along with the other audio recordings and double check the filename such that it matches the format of the existing image filenames already there.
1. Open the "gameScript.js" file and find the list of "var narrations" in line 2. Then, go to the end of line 2 and add the new narration filename/s at the end of the list, in order of its numerical sequence, WITHOUT its file type in quotes. Match the format of the other items in the list (Note: To find out what the file type of the audio recording is, open the folder where the Narration files are and look at the part of the file name that comes after the period. Usually, you'd find .mp3 or .wav). You may either copy and paste the file name/s as you see in the folders on the list or type them out manually on to gameScript.js. Make sure to remove its file type from the listing.