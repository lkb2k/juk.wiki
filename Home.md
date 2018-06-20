#Architecture

## Things To Do:
* Decide where to store the mapping of card id -> playlist and how to update it
* Run sonos http server on startup
* Run python RFID card reader on startup
* Write python code to read RFID card, look up Spotify URL and send to sonos API
  * Make sure that we debounce card reads.
