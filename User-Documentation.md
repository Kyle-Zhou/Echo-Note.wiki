# User Documentation

## Installation Instructions
- The device we used for development in Android Studio: Pixel 9 API 35
- We also used a physical Samsung Galaxy s9 throughout testing & development
- The project is completely buildable from our main branch on GitLab and we also have a runnable APK as well

- If running from main:
    - Go to `Tools` -> `Device Manager` -> navigate to the new side window.
    - Click `+` -> `Create Virtual Devic`
    - Search for "Pixel 9" -> select `Pixel 9` -> click `Next`
    - Choose the `VanillaIceCream` system image -> click `Next` -> `Finish`
    - Go to `File` -> `Sync Project with Gradle Files`. This may take a while, ensure the files have been synced before continuing to the next step.
    - Click the run button. This runs the image in the Pixel 9 emulator.
- If running APK:
    - Ensure the emulator is set up as mentioned above and start the pixel 9 simulator
    - Drag and drop the APK into the simulator screen
## Usage Guidelines

Currently, Echo Note has the following key pages/features that enable users to record and store summaries of audio memos. Users can apply this functionality to tasks like writing notes for a lecture, summarizing the key points of a doctor's visit, or any other time a user may want to track/summarize an audio message.

### Login, Signup
The login and signup screens ensure the user has filled all mandatory fields, that the email provided is a valid format, that the password is long enough, and that the correct credentials are entered.

<div style="display: flex; justify-content: space-around; align-items: center;">
  <img src="https://github.com/user-attachments/assets/8b99c1a3-8e11-4a5e-a385-66ad42a1ce9b" alt="Signin" width="200" />
  <img src="https://github.com/user-attachments/assets/2e6f0810-ea45-4ccd-8a14-f2458ecad916" alt="Signup" width="200" />
  <img src="https://github.com/user-attachments/assets/997e2127-18b7-4029-ae6e-d1cdf3883d7c" alt="Signup" width="200" />
  <img src="https://github.com/user-attachments/assets/c5bd6a57-5fd1-41f8-87ab-3c503beb2a0d" alt="Error" width="200" />
  <img src="uploads/9460f62a7f491b93d43bfb7237ccf261/error.png" alt="Error" width="200" />
</div>

### Home Page
Upon signing up with a new user or logging in with an existing profile, the user is brought to the home screen. The home screen displays the current folders that belong to the user. Each folder can be toggled to also display the items belonging to each folder. From this page, a user can: 
- Create a new folder
- Rename folders, notes, descriptions
- Delete folders, notes
- Move notes between folders

<div style="display: flex; justify-content: space-around; align-items: center;">
  <img src="https://github.com/user-attachments/assets/c69db955-2947-4957-8694-e77becd22dac" alt="home" width="200" />
  <img src="https://github.com/user-attachments/assets/cbf0e0c9-647b-43b4-b40c-0ef9f5e25a32" alt="new_folder" width="200" />
  <img src="https://github.com/user-attachments/assets/c3fcacc4-4539-4f3d-b2c0-e3bba1e5eee0" alt="item" width="200" />
  <img src="https://github.com/user-attachments/assets/06543fed-8425-4742-83bc-0f6077b02c1a" alt="itemMove" width="200" />
</div>

### Viewing Existing Notes
From the home page, a user can click on a note. This brings the user to a new page where they can view the contents of their note.

<div style="display: flex; justify-content: space-around; align-items: center;">
  <img src="https://github.com/user-attachments/assets/e99f5afe-c7fb-4f5c-9077-86b9908c6b1b" alt="itemView" width="200" />
  <img src="https://github.com/user-attachments/assets/bd66269d-8b53-47dd-ad99-669c7e4c9122" alt="itemOption" width="200" />
</div>

### Adding a New Note
A user can create a new note by clicking on the + button in the bottom navigation bar. This takes the user to a new page where a user can choose to record new audio, upload an existing recording, or manually enter text. After the audio is transcribed, the user can verify the text has been recorded correctly and then submit the transcription to be summarized. Finally, the user can choose to save the summary and name it accordingly.

<div style="display: flex; justify-content: space-around; align-items: center;">
  <img src="https://github.com/user-attachments/assets/65eaadb3-fd02-42f8-bcb6-3cc6a18da858" alt="record" width="200" />
  <img src="https://github.com/user-attachments/assets/2fbaff2a-b5fa-4def-a15d-1321eef25be7" alt="text" width="200" />
  <img src="https://github.com/user-attachments/assets/945171c1-f422-4720-aa08-747be4b03f93" alt="summarize" width="200" />
</div>

