# ENIGMA SIMULATOR — PHASE 1

## Project Overveiw
This project is about building a simple Enigma machine in Python. The machine turns a message into secret code, and the same machine settings turn the code back into the message. We use four classes that work together: a plugboard, rotors, a reflector, and the machine that connects them.

## Project Structure
- 'enigma.py': the simulator (4 classes, a extra function, and the command-line program)
- 'test_enigma_public_simplified.py': the public tests
- 'README.md': this file

## Overview
The code has 4 classes. A function called 'make_machine' builds them together, and 'main' runs the program.

### 1. Plugboard
- pairs: the letter pairs that are swapped
- swap(signal): swaps a letter with its partner, or leaves it the same if it has no partner

### 2. Rotor
- name: 3 rotors
- position: the letter in the window (A-Z), checked when it is set
- at_notch: True if the rotor is at its notch letter
- advance(): moves the rotor one step
- forward(signal): sends a letter through the rotor wiring
- backward(signal): sends a letter back through the wiring the opposite way

### 3. Reflector
- reflect(signal): sends the signal back to the rotors. A letter is never sent to itself.

### 4. EnigmaMachine
- positions: the three window letters (left, middle, right)
- set_positions(letters): resets all three windows
- _step_rotors(): moves the rotors using the notch rules and the double-step
- encipher_letter(letter): moves the rotors, then sends one letter through the full path
- process_text(text): encrypts a whole message and ignores spaces, numbers and punctuation

## How to test the code
- python3 -m doctest -v enigma.py
- python3 -m unittest -v test_enigma_public_simplified.py

## Limitations
- All ring settings are fixed at A. There is no ring-setting option.
- Only rotors I, II, III and reflector B are available.
- Only letters A-Z are used. Spaces, numbers and punctuation are removed and do not move the rotors.