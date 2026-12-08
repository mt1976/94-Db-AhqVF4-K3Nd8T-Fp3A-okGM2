# Story: System Default theme for Fusion v3

## User story

As a Fusion v3 user, I want to choose **System Default** for the Light/Dark mode setting, so that Fusion follows my operating system's appearance and updates when that appearance changes.

## Acceptance criteria

1. **System Default** is available alongside **Light** and **Dark** in the theme setting.
2. When **System Default** is selected, Fusion uses the current operating system color-scheme preference:
   - Light preference → Fusion uses Light mode.
   - Dark preference → Fusion uses Dark mode.
3. If the operating system preference changes while Fusion is open, Fusion switches to the corresponding mode without requiring a page reload or restarting the app.
4. The selected **System Default** setting remains selected when Fusion is reopened, and the theme reflects the operating system's current preference.
5. Selecting **Light** or **Dark** continues to apply that mode regardless of the operating system preference.

## Notes

- Follow the existing theme-setting persistence behavior.
- Apply the selected mode consistently across the Fusion v3 UI.
