## Variable types:
string, number/boolean, array

## Basic syntax:
**Variable declarations:**
```
a = 5
b = 'a string'
c = array(4)
d = c[2]
```

**Statements:**
```
expressions = a + b * c / d + (5 - 2)
string_concat = 'a string ' + "another string"
and = a & b
or = a | b
not = !a
```

**If block**
```
if (a < b) & (c < d) {
  // Do something
} else if (a > b) {
  // Do something
} else {
  // Do something
}
```

**While block**
```
i = 0
while i < a {
  if b = i {
    break
  }
  if c = i {
    continue
  }
  i = i + 1
}
```

## Common functions:
// Convert n to string.\
**string(n: number): string**\
// Convert s to number.\
**number(s: string): number**\
// Wait in seconds. This won't block the main process.\
**wait(seconds: number)**\
// Quit the script and returns to main process. When the process execute the script in next frame, it will continue at where yield's called.\
**yield**\
// Create a new array.\
**array(size): array**\
// Returns length of string/array.\
**length(a: array/string)**\
// grep a string\
**string_grep(s, subs: string): string**\
// Split a string into multiple parts.\
**string_split(s, delimiter: string): array**\
// Find location of substring in a string.\
**string_find(s, subs: string): number**\
// Delete substring in a string.\
**string_delete(s: string; index, count: number): string**\
// Replace all old with new.\
**string_replace(s, old, new: string): string**\
// Returns system's ticks, in miliseconds.\
**ticks: number**\
// Returns random decimal range from 0 to n-1\
**random(n: number): number**\
// Returns a random number range from 0-1\
**rnd: number**\
// Get OS name\
**os: string**\
**pi: number**\
// Newline\
**nl: string**\
**sign(n: number): number**\
**round(n: number): number**\
**sin(n: number): number**\
**cos(n: number): number**\
**tan(n: number): number**\
**cot(n: number): number**\
**min(n1, n2: number): number**\
**max(n1, n2: number): number**

## Satania-specific functions:
// Tells Satania to talk.\
**talk(message: string)**\
// Show a notification at top-left of the screen.\
**notify(message: string)**\
// Run a process by name. Returns the same parameter pass to the function.\
**process_run(process: string): string**\
// Check if a process is running by Satania.\
**process_is_running(process: string): boolean**\
// Returns process's output pipeline.\
**process_result_get(process: string): string**\
// Stop all animations.\
**sprite_animation_stop_all**\
// Load a model (supports X3D, Spine, images, glTF, Cocos2D, Starling)\
**sprite_load(sprite: string)**\
// Set animation's interval in seconds.\
**sprite_animation_speed_set(animation_name: string; total_time: number)**\
// Play an animation by name\
**sprite_animation_play(animation_name: string; loop: boolean = false)**\
// Returns true if animation is playing.\
**sprite_animation_is_playing(animation_name: string): boolean**\
// Stop an animation.\
**sprite_animation_stop(animation_name: string)**\
// Scale the sprite.\
**sprite_scale_set(scale: number)**\
// Set sprite visibility\
**sprite_visible_set(visible: boolean)**\
// Get sprite visibility\
**sprite_visible_get: boolean**\
// Returns true if Sit on Window is turned on.\
**is_sow: boolean**\
// Returns true if Fanservice is turned on.\
**is_lewd: boolean**\
// Returns true if Silent is turned on.\
**is_silent: boolean**\
// Returns true if Speech Recognition is turned on.\
**is_speech_to_text: boolean**\
// Set a flag. Result stores in configs.json.\
**flag_get(flag: string): string**\
// Get a flag from configs.json.\
**flag_set(flag: string; value: string)**\
// Load an .evil scheme file. This will also stop the current script.\
**scheme_load(scheme_name: string)**\
// Returns Default Evil Script.\
**scheme_default: string**\
// Delta Time, in seconds.\
**delta_time: number**\
// Tells Satania to check for email's connection.\
**email_load: boolean**\
// Returns number of unread emails.\
**email_unseen_count: number**\
// Get email's sender.\
**email_sender_get(email_index: number): string**\
// Get email's subject.\
**email_subject_get(email_index: number): string**\
// Returns true if Satania is loading emails.\
**email_is_loading: boolean**\
// Returns true if Satania is succeeded in loading emails.\
**email_is_success: boolean**\
// Returns true if IMAP is configured in Settings.\
**email_is_configured: boolean**\
// Play a sound in _sounds_ directory.\
**sound_play(sound_name: string)**\
// Set chat mode:\
// - CHATMODE_CHAT\
// - CHATMODE_SEARCH: Next chat will open search engine. Return to CHATMODE_CHAT after that.\
**chatmode_set(chatmode: number)**\
// Open an URL using default web browser.\
**url_open(url: string)**\
// Retrieve HTML from URL.\
**url_get(url: string): string**\
// Check if url_get is finished.\
**url_is_success(url: string): boolean**\
// Get HTML result from url_get.\
**url_result_get(url: string): string**\
// Extract data from HTML string.\
**url_query(data, xpath: string): array**
