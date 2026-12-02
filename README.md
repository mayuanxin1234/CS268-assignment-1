# CS268 Assignment 1

This is an assignment to investigate the signal propagation path loss due to different density in buildings and building material walls

In this project, we explore the NS3Sionna model as published in this [paper](https://ieeexplore.ieee.org/document/11416882). The original code can be found [here](https://github.com/tkn-tub/ns3sionna)

It contains all the baseline, low, medium and high density codes as discussed in the [powerpoint](https://docs.google.com/presentation/d/1wfLsibkrc5rlo6NKeCuAlxO8ckw1g2jBP6OJJiGIfbg/edit?usp=sharing). Please also find the detailed installation instructions in the last few slides.

## Linux/Mac

For linux/Mac users, you could just follow the original code installation [instructions](https://github.com/tkn-tub/ns3sionna).

Please follow slide 20 to install all the necessary extensions on blender to convert locations into .xml buildings for NS3Sionna.

The suggested Ubuntu version for Windows Susbsystem for Linux(WSL) is 22.04, python version of 3 and blender version of 4.2.

## Windows

For windows users, follow the original code installation [instructions](https://github.com/tkn-tub/ns3sionna) for NS3.

Note: you have additional steps outlined in the powerpoint slide 19 for the Nvidia OptiX workaround.

Please follow slide 20 to install all the necessary extensions on blender to convert locations into .xml buildings for NS3Sionna.

The suggested Ubuntu version for Windows Susbsystem for Linux(WSL) is 22.04, python version of 3 and blender version of 4.2.

## Task 1: Investigate the effect of density of buildings on signal strength

In this task, you will investigate the effect of density of buildings on signal propagation strength of 4G LTE signals.

Please find examples of ns3sionna code located in the folder below:

```
examples/

```

Note that the examples are written in Wifi packets. You have to come up with your own 4G LTE signal packets NS3 code. You should have a .cc file and a .sh file to run the program.

Your generated .xml files in blender should be located in:

```
model/ns3sionna/models

```

You should investigate 4 different densities, baseline (no buildings), low density, medium density and high density. Report the wideband path loss(dB), Reference Signal Received Power (dBm), location of your trasnmitter and receiver (x,y) and the receiver height. Transmitters should use a default height of 30m. In this experiment, you will only cosnider 1 receiver and 1 transmitter. Choose the location of receivers and transmitters such that they are approximately 450m apart.

Note: If you do not have any signal received, you could vary the distance or receiver height. Report this in your report.

## Task 2: Investigate the effect of material of building walls on signal strength

In this task, you will investigate the effect of material of building walls on signal propagation strength of 4G LTE signals.

Using your program generated above, conduct an experiment on the medium density using 4 different materials, glass, concrete, metal and marble.

Report the wideband path loss(dB), Reference Signal Received Power (dBm), location of your trasnmitter and receiver (x,y) and the receiver height. Transmitters should use a default height of 30m. In this experiment, you will only cosnider 1 receiver and 1 transmitter. Choose the location of receivers and transmitters such that they are approximately 450m apart.

Note: If you do not have any signal received, you could vary the distance or receiver height. Report this in your report.

## Task 3: Investigate the effect of distance on signal strength

In this task, you will investigate the effect of distance on signal propagation strength of 4G LTE signals.

Using your 4 building densities code generated above, vary the distance between reciver and transmitter to find the line of sight distance vs non line of sight (sharp decrease in received signal power). 

Report the wideband path loss(dB), Reference Signal Received Power (dBm), location of your trasnmitter and receiver (x,y) and the receiver height. Transmitters should use a default height of 30m. In this experiment, you will only cosnider 1 receiver and 1 transmitter. Plot a graph of reference signal received power against distance.

Note: If you do not have any signal received, you could vary the distance or receiver height. Report this in your report.

## Bonus

 This code has a random walk parameter, investigate how does the parameter changes the wideband path loss and reference signal received power. Provide suitable explanations for the results.
