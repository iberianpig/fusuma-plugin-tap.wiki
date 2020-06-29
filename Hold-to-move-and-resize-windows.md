* 4 fingers hold → Handle and move the active window
* 4 fingers hold + Shift key → resize the active window

Ref: https://help.ubuntu.com/stable/ubuntu-help/shell-windows-states.html.en

## Dependencies

* [fusuma-plugin-sendkey](https://github.com/iberianpig/fusuma-plugin-sendkey)
* [fusuma-plugin-keypress](https://github.com/iberianpig/fusuma-plugin-keypress)

```yaml
hold:
  4:
    sendkey: "LEFTALT+F7" # move window
    keypress:
      LEFTSHIFT:
        sendkey: "LEFTALT+F8" # resize window
```