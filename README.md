# keyboard
<img width="266" height="256" alt="image" src="https://github.com/user-attachments/assets/0b1ecc17-d5be-43c1-9218-529fd5aad4bb" />

I was very curious to make a keyboard where you could record notes and play them back cycling through different instruments which was my inspiration for this project.

It works like the midi-keyboard (the starter for half-life) but you can record notes.
<img width="527" height="384" alt="image" src="https://github.com/user-attachments/assets/2fd0723c-6716-49d3-a69e-b3c0f85ea223" />
## parts
- The pads you see are conductive and when tapped produce a signal travelling to the microcontroller to play a sound 
- used a rotary encoder to choose different instruments
- switches to record , play and pause
- a esp-32 S3 Zero as the microcontroller
- SK6812 MINI-E Neopixels as back lighting

## how it works
- the board contains 3 buttons , record to record, play to play recorded notes and pause to pause the recording / note
- the board contains a rotary encoder to switch between dif instruments
- the code simply stores the notes in a matrix when recording allowing you to replay the entire matrix.
- you will need to plug your device into your computer and use software (any software allowing you to connect and play midi notes) which will use your
  device in order to play the notes you produce

- this board also contains SK6812 MINI-E Neopixels as backlighting:
<img width="290" height="119" alt="image" src="https://github.com/user-attachments/assets/86166dd6-19bc-4109-9914-b6eedad72a12" />

link to keycap design:

[
https://cad.onshape.com/documents/160b7075ec2529beb78d58e8/w/3dc58f998ddc61faabf505a4/e/526e4715712241669ee08e99?renderMode=0&uiState=6b289880c8fefc3040fe954c](https://cad.onshape.com/documents/160b7075ec2529beb78d58e8/w/3dc58f998ddc61faabf505a4/e/526e4715712241669ee08e99?renderMode=0&uiState=6b289880c8fefc3040fe954c)


Schematic below :

<img width="485" height="431" alt="image" src="https://github.com/user-attachments/assets/ea6fac76-b2de-4a3b-b872-189397a9caf4" />

<img width="554" height="329" alt="image" src="https://github.com/user-attachments/assets/7f4fdcff-e406-4a47-8253-032b768424fe" />

