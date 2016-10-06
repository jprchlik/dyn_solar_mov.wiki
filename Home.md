Welcome to the dyn_solar_mov wiki!

This code creates a movie using ffmpeg and sunpy, which easily adds files and subtracts files in a given time span (in days). As the program help states:

run_video_wall.py is a program that creates a movie using solar AIA 193.
The command takes many arguments but many values are filled in by default if you are running for the video wall at SAO
python run_video_wall.py -f <--sdir> -i <--addinfo> -w <--width> -h <--height> -r <--frate> -m <--outmov> -lh <--laghour> -lm <--lagmin> -d <--dpi> -p <--nproc> -s <--span> -c <--caden>
 -f <--sdir> : The directory where all of the file creation occurs. This directory must already exist, but the program will create all subdirectories.
 -i <--addinfo> : Adds information about AR regions including position, number of flares, and number of sunspots (Default = True)
 -w <--width> : Width of the image and created movie in pixels (Default = 1900)
 -h <--height> : Height of the image and created movie in pixels (Default = 1144)
 -r <--frate> : Frame rate of the output movie (Default =25)
 -m <--outmov> : Output movie filename (do not add extension) (Default = dailysun)
 -lh <--laghour> : Lag time between the current UTC time and the output movie time in UTC in hours (Default = 0.00)
 -lm <--lagmin> : Lag time between the current UTC time and the output movie time in UTC in minutes (Default =40.00)
 -d <--dpi> : Dots per inch in the created images (Default =300)
 -p <--nproc> : Number of processors to used (Default = 10)
 -s <--span> : The lengths of the movie in days (Default = 2)
 -c <--caden> : Cadence of the movie in minutes (Default = 6.00)
