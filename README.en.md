[Español](README.md) · **English**

![architecture](infograficoREADME.jpg)

# WolframAmadeus

![architecture](images/architecture.png)

### [Software video tutorial (Spanish)](https://www.youtube.com/watch?v=D2h2Vl4OYZs&t=1s)

### [Description in English](https://medium.com/@diegoignacioortega/music-of-mathematica-70ccdfeb2e42)

## Communication protocol between Mathematica and SC

#### A client–server system where Mathematica is the server and SC is the client.
The server writes the information to a text file and the client reads the information from the file.

I am not using a traditional communication protocol. It is quite rudimentary, in fact.
Both codes must run in parallel: SC and Mathematica.
You need Mathematica 9 installed to run the code.
(The code runs but does not behave as expected on newer versions of Mathematica; I suspect newer versions discontinued some of the functions I am using.)

![architecture](images/UI.png)
## How it works
1. Once both codes are running in parallel ([watch the tutorial](https://www.youtube.com/watch?v=D2h2Vl4OYZs)):
- WolframAmadeus/WolframAmadeus_01102016.scd
- WolframAmadeus/wftemp/Integ-deriv_Program (con tabulacion).nb
2. The communication protocol consists of a (pseudo) client–server system where Mathematica checks every X milliseconds whether any of the temporary files in wftemp corresponding to the different calculation processes has been modified.
3. If SC modifies the .txt file with a new mathematical function, Mathematica has about 0.6 s (a very long time) to read the text file and start processing the function. After this time, the file is reset to a default value (zero).
4. Mathematica then processes this integral/differential calculus function, which had to be written in SC by the user in textFormat (not pleasant to write, I know; you are welcome to improve it ;)).
- Keep in mind the function can be very complex; Wolfram Mathematica can solve the hardest integrals, and every engineer has used its web service (much slower than the embedded one in the IDE) for this in a matter of seconds.
5. Once solved, the function is sent back to SC with the same communication protocol.
6. SC then uses the array of values from the plot of the function's general response to be streamed by each of the modules listed below.

### Components

#### 1 Mathematical processing server

Integrating function and differentiating function
Performs with Wolfram Mathematica (version 9) all the calculus operations sent by SuperCollider and returns a general solution to the problem, as well as the points of the graph of the mathematical function. Such a graph will be used by SuperCollider to fill a one-dimensional array of values that will be served in parallel streams to different audio generators to build the sonic experience.

#### 2 GUI and parameter assignment

In this section, patterns, scales and effects will be created from synths and unit generators.

#### 3 GUI — user interface.

## Modules
The project is divided into function modules so they can be programmed simultaneously.

- Integration module
Integration function returning the solution and the plot

- Differentiation module
Differentiation function returning the solution and the plot

- Pattern module
Function that will generate a percussion pattern if the solution graph controls the volume of the root signal

- Reverb module
Function that will generate a reverb if the solution graph controls a reverb on the root signal

- Phase-shift module
Function that generates a phase shift if the solution graph controls the phase of a root signal

- Pulse module
Function that generates a pulse when we want the graph to control the pulse rate

- Panning module
Function that pans the root synth

- Vibrato module
Vibrato on the root synth

- Delay module
Delay on the root signal

By Diego Ignacio Ortega
