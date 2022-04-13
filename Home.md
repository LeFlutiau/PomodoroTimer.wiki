# Welcome to the PomodoroTimer wiki!

## Why this application ?

I used to work with Pomodairo (https://github.com/leonardoamx/pomodairo) - great great app.
But since AdobeAir is no longer supported it's impossible to use it any longer.

So this small project to create a replacement.
It's my first attempt at a C# application, so don't expect rocket science and incredible programming skills.
The only goal it to make it work the way I need.

## Features

This app implements the basic features required to support the "PomodoroTechnique (C)":
* tasks split in a maximum number of "pomodoros" of a given duration
* short pause between each pomodoro
* long pause after a number of pomodoro
* task list for a minimum daily planification

Pomodoro and pause durations can be set by the user - saved on exit.
List of tasks is saved on exit, reloaded on startup.

## Screenshots

![](https://github.com/LeFlutiau/PomodoroTimer/blob/master/PomodoroTimer/screenshots/pomodoro-timer.png)
![](https://github.com/LeFlutiau/PomodoroTimer/blob/master/PomodoroTimer/screenshots/pomodoro-options.png)
![](https://github.com/LeFlutiau/PomodoroTimer/blob/master/PomodoroTimer/screenshots/pomodoro-tasklist.png)

## TODO

* Option to mark a task as "done" in the timer window
* Option to move to the next task in the timer window
* Store completed tasks in history (file or DB) for statistics
* Add a sound at timer start
* Add option to disable sounds

## Bugs and known limitations
