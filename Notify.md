### LNXlib.UI.Notify

Allows you to display temporary notifications on the screen.

![Preview](https://i.imgur.com/82THiU6.png)

## Functions

- `.Alert(title)` Shows a notifcation with a single title.
- `.Simple(title, msg)` Shows a notification with a title and subline.
- `.Push(data)`
Pushes a notification with custom data.
The `data` paremeter is a table with the optional valued `ID`, `Duration` (seconds), `Title` and `Content`.
- `.Pop(id)` Removes the notification with the given id.