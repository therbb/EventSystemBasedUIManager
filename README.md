# EventSystemBasedUIManager

A lightweight, event-driven UI manager for Unity. UI panels listen to events on a ScriptableObject channel, so gameplay code can show or hide UI without holding direct references to it.

## How it works
- `UIEventsSO` (ScriptableObject) holds the UI events.
- Any script with a reference to `UIEventsSO` can raise them, for example:
  `UIEventsSO.EnableGameplayUIEvent.Invoke();`
- UI panels subscribe to these events and toggle themselves, which keeps gameplay and UI decoupled.

## Try the sample
Open `SampleScene` and use the keyboard:

| Key | Action |
| --- | --- |
| D / C | Enable / disable the pause screen |
| F / V | Enable / disable the gameplay UI |
| G | Show the win screen |
| B | Show the lose screen |

To use it in your own project, mirror the scene setup in `SampleScene`.

## Tech
Unity · C# · ScriptableObject event channels

Free to use and modify; please credit the author.
