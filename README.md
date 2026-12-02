 <H3>ENTER YOUR NAME T.GOSHANRAJAN </H3>
<H3>ENTER YOUR REGISTER NO. 212225040098 </H3>
<H3>EX. NO.8</H3>
<H3>DATE:2/12/2026</H3>
<H1 ALIGN =CENTER>Implementation of Speech Recognition</H1>
<H3>Aim:</H3> 
 To implement the conversion of live speech to text.<BR>
<h3>Algorithm:</h3>
Step 1: Import the speech_recognition library<Br>
Step 2: Initialize the Recognizer<Br>
Step 3: Create an instance of the Recognizer class, which will be used for recognizing speech.<Br>
Step 4: Set the duration for audio capture<Br>
Step 5: Define a variable to specify the duration (in seconds) for which the program will capture audio from the microphone.<Br>
Step 6: Display a message in the console to prompt the user to speak.<Br>
Step 7: Capture audio from the default microphone<Br>
Step 9: Use the default microphone as the audio source.<Br>
Step 10: Record audio for the specified duration using the Recognizer instance.<Br>
Step 11: Perform speech recognition with exceptional handling:<Br>
•	Attempt to recognize speech from the captured audio using the Google Speech Recognition service.<Br>
•	If successful, print the recognized text.<Br>
•	Handle specific exceptions: If the recognition result is unknown or if there is an issue with the request to the Google Speech Recognition service, print corresponding error messages.<Br>
•	A generic exception block captures any other unexpected errors.<Br>
<H3>Program:</H3>

```py
# Install packages into the exact Python environment used by this notebook.
%pip install --quiet --upgrade SpeechRecognition PyAudio

import sys
import speech_recognition as sr

print("Notebook Python:", sys.executable)
recognizer = sr.Recognizer()
duration = 15

print("Say something... (you have 15 seconds)")

try:
    with sr.Microphone() as source:
        # Calibrate against surrounding noise before recording.
        recognizer.adjust_for_ambient_noise(source, duration=1)
        print("Listening...")

        audio_data = recognizer.listen(
            source,
            timeout=duration,
            phrase_time_limit=duration
        )
        print("Processing...")

    text = recognizer.recognize_google(audio_data)
    print("You said:", text)

except sr.WaitTimeoutError:
    print("No speech detected within 15 seconds.")
except sr.UnknownValueError:
    print("Sorry, could not understand the audio.")
except sr.RequestError as error:
    print("Google Speech Recognition service error:", error)
except OSError as error:
    print("Microphone error:", error)
except Exception as error:
    print("Unexpected error:", error)
```

<H3> Output:</H3>
<img width="1207" height="252" alt="image" src="https://github.com/user-attachments/assets/3fe09817-c255-47d0-a454-c4f61beabb8a" />


<H3> Result:</H3>
Thus, The implementation of speech recognition is executed successfully.
