# Can You See the Data: An exercise in Quantifying Chromesthesia:

---

"Can You See the Data" was the name of my submission for the **2024 Art of Science Competition** held at the University of Rochester annually. 
The project is a visualization of the song "Can You Hear the Music" from the movie Oppenheimer based on my own sense of Synesthesia.

# Background:
---
I have always had Synesthesia, which is described by Google as "... a harmless, involuntary neurological condition where stimulation of one sense triggers automatic, consistent experiences in another, such as tasting words, seeing colors with music (chromesthesia), or perceiving letters as colored (grapheme-color synesthesia). Affecting about 1-4% of people, it is often hereditary and considered a unique cognitive trait rather than a disorder, frequently aiding memory and creativity". 

I started to notice that many of the movies I love all have a soundtrack who's chromesthesiatic color palette matches the color palette of the movie itself. I wanted to experiment with this notion and quantify it using Data Science. 

<img width="735" height="612" alt="image" src="https://github.com/user-attachments/assets/be67dd9a-1972-4fa6-af19-2a60c855c4a9" />


The included code is divided into two parts:
- Exploratory Data Analysis 
- Chromesthesiatic Visual plots of the different orchestral parts separate and together

# Explanation:

---

To represent the different parts of the song, I used a MIDI file that I pulled off of a sheet music website and parsed it using a MIDI 3rd Party Python Library. I then plotted it based on note type, volume, time it was played, duration, etc. Most importantly, I plotted it based on note and what color that "activated" in my brain. this resulted in the following plots:

<img width="1080" height="1080" alt="Can_You_See_The_Data" src="https://github.com/user-attachments/assets/5a0f9c75-46eb-4e70-9373-7a0e80af873c" />
![Can_You_See_The_Data_Submission](https://github.com/user-attachments/assets/bb85ef75-8636-415a-94f9-863df78444a5)



# Result:
---
Pretty good, honestly! Some of the colors that I used were a little too bold, but it did seem to line up with a lot of the color palattes that I looked up for the Oppenheimer movie. In the future, I'd like to use a GLSL shader to make an animation of the song, and to change the colors based on further dimensions like how notes are used in chords (as notes' colors changes based on what chord, what part of the chord they play, etc.) and what type of instrument is playing said note.


# Appendix:
---

Contest Link (for further information): (https://www.hajim.rochester.edu/art-of-science/index.php) 


Update:
Transferring
