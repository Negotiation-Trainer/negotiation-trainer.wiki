![STT TTS](https://github.com/Negotiation-Trainer/negotiation-trainer/assets/44977618/86baa8f7-dafa-4f6e-9d25-1fc322a9ce75)
## Text to Speech
Text to speech will be used by the dialogue system trough the speech presenter to give the ai players a voice. To have a flexible solution the actual implementation is build against an interface making it easy to swap out the specific text to speech implementation. The interface looks like this: 

![image](https://github.com/Negotiation-Trainer/negotiation-trainer/assets/44977618/8e238ccb-195c-4094-a302-de7e7d32cbf4)

## Speech to Text
Speech to text will be used to give the player the ability to talk with the ai players. It wil be trigger by a button in the UI. Just like Text to speech this is also build against a interface to be more flexible. The interface looks like this:

![image](https://github.com/Negotiation-Trainer/negotiation-trainer/assets/44977618/4e87916d-5df4-415d-8aef-d6f42ebdc5c8)
![image](https://github.com/Negotiation-Trainer/negotiation-trainer/assets/44977618/7685ff05-9791-4144-802f-6e0fd5951558)

The Speech Transcribe event is fired very regularly with text the STT recognises. but only at the end will the property isFinal be true. this is when the player stopped talking and its the final version of the recognition. this is what will be send to the AI.
