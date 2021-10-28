# Disclaimer: This document will be updated in the coming days - This document is based on v1.1.0

# Scripts
- **PomodoroTimer.cs** - Our main component which is responsible for controlling the timer which includes many helper functions such as:
	-  `Play()`
	-  `Pause()`
	-  `Restart(bool isCompleted)`
	-  `SwitchState()`
	-  and many more...(See the class for a full list of methods)

<img src="https://github.com/adrian-miasik/unity-pomodoro/blob/develop/sources/dev/components.png" width="640"/>

## Interfaces
- **ITimerState.cs** - Any class that implement this method will have to define a body method for `StateUpdate()`.  Then anytime the timer changes state such as transitioning from `SETUP` to `RUNNING`, all classes that implement this method will have their `StateUpdate()` method invoked. See enum `PomodoroTimer.States` for context.

## Core
Core scripts are intended to be used for a **generic purpose**.

| Script/Class Name    | Purpose                                                                                                                                                                                        | High Level Use                                                                                                         |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **BooleanSlider.cs** | A generic toggle in the form of a slider that is used to switch between two states.                                                                                                            | Used for switching the timer from work to break mode. (and vice versa)                                                 |
| **BooleanToggle.cs** | A generic toggle in the form of a flip/flop sprite. Supports the following property changes: sprite, tint, and z-rotation. Perfect for 2D use.                                                 | Used on the information button on the top right for switching between timer controls and the information / about page. |
| **ClickButton.cs**   | A generic button that is used to interact with the software and trigger events based on user input. Supports animations, click hold curves, unity events, and sound FX (with pitch variation). | Used on all of our application buttons.                                                                                |

## Components
Components scripts are intended to be used for a **specific purpose**.

| Script/Class Name         | Purpose                                                                                                                                                                                                                                        |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **DoubleDigit.cs**        | A text field that displays two digits to the user which can be manipulated when the timer isn't running. Intended to represent either HOURS, MINUTES, or SECONDS. (See PomodoroTimer.Digits enum)                                              |
| **RightButton.cs**        | A button used to play/pause the timer. Not a ClickButton since this component relies on the pomodoro timer state and has custom functionality based on the state. Intended to be used in conjunction with a ClickButton core component though. |
| **WriteVersionNumber.cs** | A script that will write the users current software version to a specific text label.                                                                                                                                                          |

## Editor
Editor scripts are designed for changing the front end of Unity when using their associated core scripts.
- **BooleanToggleEditor.cs**
- **ClickButtonEditor.cs**

