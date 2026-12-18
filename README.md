Problem:
In the Al Dhafra region, Nurses are often overworked, overburdened, and stuck on long shifts, especially during tourist or festival hours. This lowers efficiency and raises the chance of mistakes.
Routine check-ins take up a lot of time that could go to actual hands-on care.

Solution:
Care-Patrol is a hospital helper robot with its own website/dashboard. A nurse assigns which patient to visit and what to check.
The robot travels to the room, asks the instructed questions, listens through its mic, speaks through speaker, captures a photo for evidence and confirmation,
and lastly, the AI (Gemini) recieves all this information,summarises/compiles it, and sends a full report with a transcript and summary to the dashboard.
It stays optional; if a patient wants a real human instead, they can ask Care-Patrol to call a nurse and the nurses phone will recieve a sounded alert saying "Patient ___ needs a nurse".

Useful feature: You can add more patients and directions in the Conversation tab so it is versatile between different hospitals.

Impact on Liwa and Al Dhafra:
In Liwa and the Al Dhafra region, clinics and hospitals can get especially busy during festivals and peak travel periods. 
Care-Patrol is designed to help handle routine checkups and follow-ups so local nurses have extra support when demand increases.
This saves time for the patient AND staff, the nurses have shorter shifts and better health, leading to increased efficiency and fewer mistakes. And the patient gets routine checkups without having to wait
a substantial amount of time for an already busy and overworked nurse. It is designed to save time and efficiency.

Sustainability:
Hospitals in Al Dhafra always have ongoing check-in needs, so the workflow stays useful over time. 
Using reusable hardware, a browser dashboard, and versatile check-in instructions makes it practical to keep running and adapting over time.

How It Is Different From Existing Tools:
Many existing hospital tools are fixed wall call buttons, expensive commercial robots, or manual forms.
Care-Patrol combines low-cost hardware, customizable nurse-assigned checks, live transcripts/photos, and an option for the patient to choose between the nurse and the robot.



AI Tools Used:

Google AI Studio

Gemini models for summarizing and generating reports, as well as voice/TTS for the robot's speech.

Testing and Demo Notes:

Patient 1 in the demo video: A friend role-played as the nurse with a dummy patient that he also voice acted

Patient 2 in the demo video: Tested with two volunteers, my mother acting as the nurse and my sister as the patient.



How to Try It:

Open the Care-Patrol HTML dashboard in a browser (Link: m738x.github.io/Tatweer-Project/).

Navigate to the "Conversation" tab.

Choose Robot + AI mode (with the Google AI studio API key).

Click Start session, answer the questions asked by the robot (confirm you are the nurse), assign a patient to visit and what to ask for (e.g: Pain level, Discomfort, complaints, etc), Once the patient answers all questions,
it should automatically return back to the starting point.

Review the full report with generated transcript, photo, and summary in the Reports inbox or export as TXT, JSON, or HTML.




Change-log since Milestone 3: 

Fixed a few glitches in movement and speech.

Adjusted Center of Gravity (CG) on the robot to maintain balance while travelling.

Added more details to the website, mentioned impact in Al Dhafra and how its sustainable (More pitch slides in the introductory slides during the beginning).

Added a UAE color theme to the website.

Fixed UI glitches in mobile phones due to their aspect ratio.

Rewrote the About page and added details to pages: Robot stats and Troubleshooting.

Added a UAE flag and a Liwa logo on the robot to represent our culture and heritage. 
