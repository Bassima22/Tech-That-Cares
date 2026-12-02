# Tech That Cares 💊

Tech That Cares is a programmable, Arduino-based smart pill box I built for an elderly care home. When a dose is due, a buzzer sounds and an LED lights up next to the correct compartment. A single push button lets the resident acknowledge any reminder.

## Why I built it

I wanted to help residents answer two everyday questions: “When is it time for my medication?” and “Which compartment should I open?” The buzzer draws attention to the reminder, and the light shows the resident where to look.

## How it works

1. A caregiver fills the compartments according to the resident’s medication schedule.
2. The Arduino checks the time using a DS3231 real-time clock.
3. At a programmed reminder time, the buzzer sounds and the LED for the scheduled compartment lights up.
4. The resident presses the shared push button to acknowledge the reminder.

## Daily or weekly refills

The seven compartments can be organized around the resident’s routine. For a weekly refill, each compartment can hold one day’s scheduled dose. For a daily refill, the compartments can correspond to different reminder times throughout the day. The reminder schedule can be reprogrammed when the routine changes.

## Hardware

| Component | Purpose |
|---|---|
| Arduino Uno | Runs the reminder program and handles the lights, buzzer, and button |
| DS3231 real-time clock | Keeps track of the current time |
| Seven compartments | Hold medication organized by day or scheduled dose |
| Seven LEDs | Identify the compartment to open, with one light per compartment |
| Buzzer | Sounds when a dose is due |
| One push button | Lets the resident acknowledge a reminder for any compartment |

## What I learned

I gained hands-on experience with Arduino programming, reading time from a real-time clock, and coordinating LEDs, a buzzer, and a button. Designing for an elderly care home also shaped the interface: whichever compartment lights up, the resident uses the same button to respond.
<img width="1128" height="632" alt="image" src="https://github.com/user-attachments/assets/8971e7e6-6203-4201-a693-d093f54a93d8" />
<img width="375" height="625" alt="image" src="https://github.com/user-attachments/assets/08471a55-f933-4bda-9d5d-858e44f80a8b" />

