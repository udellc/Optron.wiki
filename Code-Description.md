# Overview
## Structure
## Program Flow Diagram
**Declare and include libraries**
#include <Arduino.h>
#include <AsyncDelay.h>
#include "Headers.h"
#include "Patterns.h"

**Include Sensors:**
#include <ZX_Sensor.h>

**Specify the pin that you are getting input from**
pinMode(Pin, INPUT);
delay(3000);
**Tell FastLED about the LED strip configuration**
FastLED.addLeds<LED_TYPE,COLOR_ORDER>(leds, NUM_LEDS).setCorrection(TypicalLEDStrip);
**set master brightness control**
FastLED.setBrightness(10);

# Light Pattern Input

## Serial Commands

## Parameter Array Parsing

## Pattern Functions

## Instantiating Patterns

## Calling Patterns
### Enable Array (set from serial input)

## Other

# Sensor Serial Output
## Sensor types, what the data looks like
## Glitter outputs coordinate of 
