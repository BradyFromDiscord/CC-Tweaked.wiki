An event is any occurence that can be detected by any Computer, Turtle, or Pocket Computer, 
such as a key being pressed, a redstone input changing, a disk being inserted into a disk drive, etc. 
A list of all event types can be found below. 
To listen for any events (or a specific event), use [`os.pullEvent()`].

Every event type returns values based on the result of the event 
(i.e. the event type `char` will return the value of the letter that was typed).
## Event types
| Name              | Description                                               | Return values |
| ----------------- | --------------------------------------------------------- | ------------- |
| char              | Fired when text is typed on the keyboard                  |               |
| key               | Fired when a key is pressed on the keyboard               |               |
| key_up            | Fired when a key is released                              |               |
| mouse_click       | Fired when a mouse button is pressed                      |               |
| mouse_drag        | Fired when the mouse is moved after clicking.             |               |
| mouse_scroll      | Fired when a mousewheel is scrolled.                      |               |
| mouse_up          | Fired when a mouse button is released                     |               |
| paste             | Fired when Ctrl + V is pressed on the keyboard            |               |
| redstone          | Fired when the state of any of the redstone inputs change |               |
| disk              | Fired when a disk is inserted into an adjacent disk drive |               |
| disk_eject        | Fired when a disk is removed from an adjacent disk drive  |               |
| peripheral        | Fired when peripheral is attached                         |               |
| peripheral_detach | Fired when peripheral is removed                          |               |
| timer             | Fired when a timeout started by os.startTimer() completes |               |
| alarm             | Fired when a time passed to os.setAlarm() is reached      |               |
| rednet_message    |Fired when a rednet message is received from the rednet API|               |
| modem_message     |Fired when a modem message is received from the modem	|               |
| turtle_inventory  |Fired when the inventory on a Turtle is changed.	|               |
| monitor_resize    |Fired when a connected monitor resizes.	|               |
| monitor_touch     |Fired when a player right clicks on a connected advanced monitor.	|               |
| term_resize       |Fired when the terminal resizes.	|               |
| terminate         | (Read full description)                                   |               |
| http_success      |Fired when [http.request()] is successful.|               |
| http_failure      |                                                           |               |
| http_check        |                                                           |               |
| websocket_success |                                                           |               |
| websocket_failure |                                                           |               |
| websocket_message |                                                           |               |
| websocket_closed  |                                                           |               |
| computer_command  |                                                           |               |
| task_complete     |                                                           |               |

[os.pullEvent()]: https://tweaked.cc/module/os.html#v:pullEvent
[http.request()]: https://tweaked.cc/module/http.html#v:request