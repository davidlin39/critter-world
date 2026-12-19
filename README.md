# Critter-World

Created by [David Lin](https://www.linkedin.com/in/david-lin-8015b1248/), [Caleb Shim](https://github.com/caleb-bit), and [Gordon Mei](https://github.com/gordonm0253/) as a semester-long project for **Cornell CS 2112 (Honors Object-Oriented Design & Data Structures)**, taught by Prof. Andrew Myers during the [Fall 2024 semester](https://www.cs.cornell.edu/courses/cs2112/2024fa/). 

## Project Introduction

Critter World is a simulation of an artificial-life ecosystem on a hexagonal grid. The grid is populated by "critters," creatures whose entire behavior is defined by a program written in a small custom language designed for this project. Each critter reads its own program every tick to decide what to do next: move, turn, eat, attack, wait, or reproduce. When a critter reproduces, its program is copied to its offspring, and that copy can mutate at random. Left running for long enough, a population descended from a single starting species will diverge into several distinct ones, purely through mutation and selection, with no changes made to the underlying simulation rules.

Critter World was completed as a graded project for CS2112. To respect the Cornell's academic-integrity policy, we do not publish any source code here. This document describes the graphic user interface, algorithms, and engineering decisions of the project for portfolio purposes only. Code samples shown below are short illustrative excerpts of the critter language (the language the project implements), not the implementation itself.

## Highlights

### Tech stack

We built this project in Java21, using JavaFX21 for the interface, JUnit5 for testing, and Gradle to manage the build.

## How We Built It

The project was built in three sequential stages, moving from the language itself, to the simulation engine that runs it, to the graphical interface that displays it.

### Stage 1: The critter language

### Stage 2: The simulation engine

### Stage 3: The graphical user interface
