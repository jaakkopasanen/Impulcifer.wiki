Welcome to the measurement guide. Here you'll find instructions and comments about what gear is needed and how to do the measurement using Audacity. Guide goes through the measurement principles using a stereo recording for simplicity. Surround recordings with one, two or multiple speakers is detailed after the stereo recording. If you have access to a surround setup, it's recommended to limit things which could go wrong and do the stereo recording first and do the surround setup recording only after that.

## Measurement Gear
Binaural microphones, audio interface, headphones and speakers are required to measure HRIR. Optionally you can have a calibrated measurement microphone for doing room correction.

Recommendation here is, if you can afford it, to buy Sound Professionals MS-TFB-2 binaural microphones with XLR connectors and Behringer UMC202HD audio interface.

### Microphones
Microphones used for HRIR measurements need to be small enough to fit inside your ears and have some kind of plug or hook for keeping the microphone capsule in place during the measurements. [The Sound Professionals binaural microphones](https://www.soundprofessionals.com/cgi-bin/gold/item/SP-TFB-2) have been proven to work well for the task. They have a small electret capsule and a plastic hook which helps securing the microphones. Pictured below is the basic model with cable taped to a loop in order to get the cable exit ears from front and help further hold the microphones in place.

Microphones are placed as close to ear canal opening as possible. Having the mics too far away from the ear canal could affect how the outer ear affects the sound and having the mics crammed too tightly into the ear canal could have huge dampening effect on the high frequencies.

![Binaural microphones](https://raw.githubusercontent.com/jaakkopasanen/Impulcifer/master/img/mics.jpg)

Some commercially available binaural microphones are:

| Model                                                                                                                                      | Noise  | Sensitivity | Price   |
|--------------------------------------------------------------------------------------------------------------------------------------------|--------|-------------|---------|
| [The Sound Professionals SP-TFB-2](https://www.soundprofessionals.com/cgi-bin/gold/item/SP-TFB-2)                                          | 36 dB  | -30 dB      | $89     |
| [The Sound Professionals SP-TFB-2 with XLR](https://www.soundprofessionals.com/cgi-bin/gold/item/SP-TFB-2-BLK-HS-MOG-XLR)                  | 36 dB  | -30 dB      | $199.95 |
| [The Sound Professionals MS-TFB-2](https://www.soundprofessionals.com/cgi-bin/gold/item/MS-TFB-2)                                          | 19 dB  | -32 dB      | $149.95 |
| [The Sound Professionals MS-TFB-2 with XLR](https://www.soundprofessionals.com/cgi-bin/gold/item/MS-TFB-2-MOG-XLR)                         | 19 dB  | -32 dB      | $259.95 |
| [Roland CS-10EM](https://www.roland.com/us/products/cs-10em/)                                                                              | <34 dB | -40 dB      | ~$80    |
| [Microphone Madness MM-BS-8](https://www.microphonemadness.com/mm-bsm-8-true-natural-over-the-ear-in-ear-binaural-stereo-microphones.html) | 32 dB  | -35 db      | $99     |
| [Soundman binaural microphone line-up](http://www.soundman.de/en/products/)                                                                | ?      | ?           | €65-145 |
| [Core Sound binaural microphones](http://www.core-sound.com/mics/1.php)                                                                    | 30 dB  | -66 dB      | $230    |
| [Core Sound high-end binaural microphones with 4060 capsule](http://www.core-sound.com/bk/1.php)                                           | 28 dB  | -34 dB      | $990    |
| [Core Sound high-end binaural microphones with 4061 capsule](http://www.core-sound.com/bk/1.php)                                           | 23 dB  | -44 dB      | $990    |

Low noise is very desirable for the binaural microphones because lower noise means better signal to noise ratio for the HRIR. All of these mics are electret microphones and as such require bias voltage (plug-in power) between 2 to 12 volts. These are typically designed to be used with digital recorders. The Sound Professionals mics with XLR connectors can be used with normal USB audio interfaces which offer significantly lower equivalent input noise performance than digital recorders. USB audio interfaces don't normally have plug-in power and therefore cannot be used with electret mics. XLR versions of The Sound Professionals mics have adapters which convert 48 volts of phantom power to 9 or 12 volts of plug-in power for the capsules. Core sound mics come with a battery box so they can be used with audio interfaces without turning on phantom power. Core sound also has a separate product for turning phantom power and XLR connectors to a plug-in power and TRS jack.

### Audio Interface
![Audio interface](https://images-na.ssl-images-amazon.com/images/I/71f0bReXkOL._SL1500_.jpg)

Audio interface is the microphone input for the PC. Excellent noise performance can be had very cheaply with [Behringer UMC202HD](https://www.youtube.com/watch?v=YquAMkHJYjA) but other popular options such as [Focusrite 2i2 2.Gen](https://www.youtube.com/watch?v=FdH5cnjmfUc) should work just as well. Just make sure the audio interface has two microphone inputs!

As mentioned above, most USB audio interfaces don't have plug-in power for electret mics and cannot be used with them without adapters. It is possible to buy or build an adapter which converts phantom power from XLR to plug-in power on 3.5 mm stereo jack, use mics which have this built in or use a battery box which provides the plug-in power.

**When using audio interface that can provide phantom power make sure you never, ever have it turned on if you are about to plug in anything else than microphones which require phantom power! 48 volts is enough to fry any electronics device!**

Alternative to a normal USB audio interface is a digital recorders which can function as a USB audio interface. Most digital recorders cannot so the options here are limited. One suitable option is [Zoom H1n](https://www.zoom-na.com/products/field-video-recording/field-recording/zoom-h1n-handy-recorder) although optimal results cannot be guaranteed since H1n has a whopping 20 dB higher input noise than Behringer UMC202HD.

Finally it is possible to measuring HRIRs with digital stereo recorders which cannot act as USB audio interface but in this case you have to play the sine sweep on PC, use the recorder without being connected to PC and then manually transfer the recorded files from the recorder's SD card to PC.

### Speakers and Headphones
![speakers](https://i.imgur.com/2KHWMA4.jpg)

In theory any decent speakers and around ear headphones work but the end result will depend on the performance of the speakers and headphones.

Low harmonic distortion is wanted for the speakers because measurements should be done with relatively high volume for better signal to noise ratio. Exponential sine sweep measurement method used by Impulcifer cancels out most of the harmonic distortion of the speakers but some residual distortion may remain. Frequency response and transient response is not so important because Impulcifer can do room correction better than what is physically possible with real speakers and sine sweeps don't have transients at all so that aspect of the speakers isn't modeled by HRIR. All in all speakers don't have to be expensive high-end devices but any decent affordable HiFi speaker should do the job sufficiently.

Headphones will have major impact on the speaker virtualization quality. Frequency response, which is normally by far the most important aspect of headphones' sound quality, isn't very critical in this application because it will be equalized as a part of the HRIR measurement process. Headphones' other qualities will have direct impact on the end result and therefore fast and well resolving headphones are recommended although any decent pair of around ear headphones can create illusion of listening to speakers in a real room. Some headphones are better suited for for speaker virtualization but it's quite not known at this time which elements affect the localization, externalization and plausibility of binaural reproduction. Electrostatic headphones and Sennheiser HD 800 at least have proven themselves as reliable tools for binaural use.

### Sound Device Setup
Input and output devices in Windows (or whatever OS you are on) need to be configured for the measurement process. One measurement is done with speakers and one with headphones so if you have different output devices (soundcard) for them then you need to configure both. For the sake of simplicity we will here go through the setup for using the audio interface for speaker output, headphone output and microphone input.

Go to Windows sound settings: Control panel -> Hardware and Sound -> Sound. Select your output device (audio interface), click Set Default and then click properties. Go to Advanced tab and select a format with highest possible bit number and 48000 Hz. Other sampling frequencies are possible but 48000 Hz is default on HeSuVi and covers all use cases. Click OK to close the output device properties. ![Output device](https://raw.githubusercontent.com/jaakkopasanen/Impulcifer/master/img/output_device.png)

Next go to Recording tab on Windows sound settings, select your input device (audio interface), set it as default and select same format from the Properties as you selected for the output device. ![Output devices](https://raw.githubusercontent.com/jaakkopasanen/Impulcifer/master/img/input_device.png)

## Recording with recorder.py
`recorder.py` is Impulcifers own playback and recording utility. It's used from command line but has been developed specifically for recording HRIRs. A single command with 7.1 speaker system can do the whole recording process.