import pyttsx3
import datetime
import speech_recognition as sr
import wikipedia
import webbrowser
import os

engine = pyttsx3.init('sapi5')
voices = engine.getProperty('voices')
# print(voices)
engine.setProperty('voice' , voices[1].id)



def speak(audio):
    engine.say(audio)
    engine.runAndWait()
    
def wish_me():
    hour = int(datetime.datetime.now().hour)

    
    if(hour>=0 and hour<12):
        speak("good morning sir!")
        
    elif(hour>=12 and hour<18):
        speak("good afternoon sir!")
        
    else:
        speak("good evening sir!")




def take_commands():
    #it takes microphone input and string output
    r = sr.Recognizer()
    with sr.Microphone() as source:
        print("listening.....")
        r.pause_threshold = 1
        audio = r.listen(source) 
    
    try:
        print("recognizing....")
        query = r.recognize_google(audio , language='en-in')
        print(f"user said :   {query}\n")
        
    except Exception as e:
        # print(e)
        print("say that again please..")
        return 'None'
    return query
        
wish_me()
speak("Hey my name is jarvis programmed by Azhan , how can i help you")
# while True:
while True:
 query = take_commands().lower()

#logic 
 if 'wikipedia' in query:
     speak("searching wikipedia")
     query = query.replace("wikipedia" , "")
     results = wikipedia.summary(query , sentences = 2)
     speak("According to wikipedia")
     speak(results)
     
 elif 'open youtube' in query :
        speak("opening youtube...")
        webbrowser.open("youtube.com")
 elif 'open google' in query :
        speak("opening google...")
        webbrowser.open("google.com")
        
 elif 'the time' in query:
        strtime = datetime.datetime.now().strftime("%H:%M:%S")
        speak(f"Sir , The time is {strtime}")
        
 elif 'open code' in query:
     codepath = "C:\\Users\\Azhan Bhayo\\AppData\\Local\\Programs\\Microsoft VS Code\\Code.exe"
     speak("opening vs code")
     os.startfile(codepath)
    
 