Welcome to the behavior_video_preprocessing wiki!
trim the video and only keep the first xx min of the video files

```
import os
import subprocess

def extract_first_minutes(source_folder, minutes):
    # Get all files from the source folder
    files = [f for f in os.listdir(source_folder) if os.path.isfile(os.path.join(source_folder, f))]

    # Filter out only video files (based on extension). You might want to expand this list.
    video_files = [f for f in files if f.endswith(('.mp4', '.avi', '.mkv', '.mov', '.flv'))]

    for video_file in video_files:
        full_path = os.path.join(source_folder, video_file)
        output_path = os.path.join(source_folder, os.path.splitext(video_file)[0] + f"_{minutes}min" + os.path.splitext(video_file)[1])
        
        # ffmpeg command to extract first XX minutes
        cmd = [
            'ffmpeg',
            '-i', full_path,
            '-t', str(minutes*60),  # Convert minutes to seconds
            '-c:v', 'copy',         # Use the same video codec
            '-c:a', 'copy',         # Use the same audio codec
            output_path
        ]

        # Execute the command
        subprocess.run(cmd)

source_directory = r"XXXXXXXXXXXXXXX"  # TODO: Change this to the path of your folder containing videos
extract_minutes = XXXXXXXXXXXXXX  # TODO: Change this to the desired number of minutes

extract_first_minutes(source_directory, extract_minutes)

```