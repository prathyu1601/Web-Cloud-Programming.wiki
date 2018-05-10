# Objective
# Mobile Programming
# Lab Assignment 3

This is an android application (TOEFL learning app) in which 3 below features are integrated into a single application
1)	Text-to-speech
2)	Speech-to-Text
3)	SQLite

On the home page, user able to find two options where he wants to learn Synonyms or Antonyms. 
![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Mobile%20Lab3/Documentation/1.jpg)

Once, the user clicks on Synonyms, user is redirected to new page which where user can see some synonyms words. The user can Click on RECORD button to record the definition of any synonym which is a Speech-To-Text conversion using Recognizer Intent.

![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Mobile%20Lab3/Documentation/Syn.jpg)

If user clicks on RECORD button, user can record his/definition which is intern saved in SQLite. 
If the user clicks on CLICK ME button, the application will read the definition for the user, which is a Text-to-Speech using TTS. 

If the user clicks on Antonym in the main page, he is redirected to the Antonyms page where the user can Record or Read the definition like Synonyms page.

![](https://github.com/prathyu1601/Web-Cloud-Programming/blob/master/Mobile%20Lab3/Documentation/Anto.jpg)

If the user clicks on first CLICK ME button, the application reads “Right is Left”.

# References
1.	https://code.tutsplus.com/tutorials/use-text-to-speech-on-android-to-read-out-incoming-messages--cms-22524
2.	https://github.com/tutsplus/Android-extToSpeech/tree/master/SMSReader/src/com/hathy/smsreader
3.	http://developer.android.com/resources/samples/ApiDemos/src/com/example/android/apis/app/TextToSpeechActivity.html
