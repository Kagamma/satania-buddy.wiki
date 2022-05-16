## Hello World
```
talk('Hello, World!')
```

## Include other scripts
#include 'data/scripts/common.evil'

## Variable types
string, number/boolean, array

## Basic syntax
**Variable declarations / assignments:**
```
a = 5 // Assign 5 to a
b = 'a string' // Assign a string to b
c = array(4) // Create an empty array with size of 4
d = [2, 3, 4, 'a string', 'another string'] // Create an array with 5 items
c[1] = 'another string' // The second element of c contains 'another string'
b[0] = 'A' // Replace 'a' with 'A' in b string
a += 2 * 5 // a = a + (2 * 5)
```

**Statements**
```
expressions = a + b * c / d + (5 - 2)
string_concat = 'a string ' + "another string"
array_concat = [1, 2, 'pine'] + [5, 7]
and = a & b
or = a | b
not = !a
pow = a^b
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

**For block**
```
for i = 0 to 4 {
  if i < 2
    continue
  break
}

for i = 4 downto 0 {
  if i > 2
    continue
  break
}
```

**For-in block**
```
for i in [1, 2, 5, 7, 9] {
  if i = 5
    break
}

for i, index in [1, 2, 5, 7, 9] { // index contains current index of i
  talk(index)
}
```

**Function declaration**
```
fn foo {
  talk('Hello')
  return
  talk("This text won't show on screen")
}

fn add(a, b) {
  result = a + b
}

foo
c = add(5, 3)
```
- _Currently function's variables are treated as global variables. This allows a much simpler virtual machine implementation in exchange for not able to perform recursions_
- _Unlike C, you need to assign return values to_ `result`

## Import external functions from dynamic libraries
```
import 'test.dll' {
  fn Add(i32, i32): i32
  fn AddDouble(f64, f64): f64
}
import 'user32.dll' fn MessageBox(i32, buffer, buffer, i32): void 'MessageBoxA' // Map MessageBoxA external function to MessageBox

MessageBox(0, '5 + 3 = ' + string(Add(5, 3)), 'Message Box', 0) // Strings are automatically converted to null-terminated strings   
```
List of supported data types:
- i8: char
- u8: unsigned char
- i16: short
- u16: unsigned short
- i32: long
- u32: unsigned long
- i64: long long
- u64: unsigned long long
- f64: double
- buffer: *char
- wbuffer: *wchar
- void: This simply tell the app the function does not return any value.

## Constants
**PI: number**\
**true: number**\
**false: number**\
**name: string**

## Common functions
// Returns type of variable.\
**typeof(v: any): string**\
// Convert n to string.\
**string(n: number): string**\
// Convert s to number.\
**number(s: string): number**\
// Wait in seconds. This won't block the main process.\
**wait(seconds: number)**\
// Quit the script and returns to main process. When the process execute the script in next frame, it will continue at where yield's called.\
**yield**\
// Create a new array.\
**array(size: number): array**\
// Create a new array with elements. This function is comparable to [] syntax.\
**array_create(elements: any): array**\
// Delete array elements.\
**array_delete(a: array; index, count: number): array**\
// Returns length of string or array.\
**length(a: array/string)**\
**random(n: number): number**\
// Returns a random number range from 0-1\
**rnd: number**\
// Get OS name\
**os: string**\
**sign(n: number): number**\
**round(n: number): number**\
**sin(n: number): number**\
**cos(n: number): number**\
**tan(n: number): number**\
**cot(n: number): number**\
**range(x, y: number): array**\
**range(x, y, step: number): array**\
**min(...): number**\
**max(...): number**

## Buffers
// Create a new buffer.\
**buffer_create(size: number): number**\
// Returns length of a buffer.\
**buffer_length(buffer: number): number**\
// Get 1-byte unsigned data from buffer.\
**buffer_u8_get(buffer: number): number**\
// Get 1-byte data from buffer.\
**buffer_i8_get(buffer: number): number**\
// Get 2-byte unsigned data from buffer.\
**buffer_u16_get(buffer: number): number**\
// Get 2-byte data from buffer.\
**buffer_i16_get(buffer: number): number**\
// Get 4-byte unsigned data from buffer.\
**buffer_u32_get(buffer: number): number**\
// Get 4-byte data from buffer.\
**buffer_i32_get(buffer: number): number**\
// Get 8-byte unsigned data from buffer.\
**buffer_u6_get4(buffer: number): number**\
// Get 8-byte data from buffer.\
**buffer_i64_get(buffer: number): number**\
// Get double-type data from buffer.\
**buffer_f64_get(buffer: number): number**\
// Write 1-byte unsigned data to buffer.\
**buffer_u8_set(buffer: number; data: number): number**\
// Write 1-byte data to buffer.\
**buffer_i8_set(buffer: number; data: number): number**\
// Write 2-byte unsigned data to buffer.\
**buffer_u16_set(buffer: number; data: number): number**\
// Write 2-byte data to buffer.\
**buffer_i16_set(buffer: number; data: number): number**\
// Write 4-byte unsigned data to buffer.\
**buffer_u32_set(buffer: number; data: number): number**\
// Write 4-byte data to buffer.\
**buffer_i32_set(buffer: number; data: number): number**\
// Write 8-byte unsigned data to buffer.\
**buffer_u64_set(buffer: number; data: number): number**\
// Write 8-byte data to buffer.\
**buffer_i64_set(buffer: number; data: number): number**\
// Write double-type data to buffer.\
**buffer_f64_set(buffer: number; data: number): number**\
// Returns pointer point to the first element of the string.\
**string_to_buffer(s: string): number**\
// Copy buffer content to string.\
**buffer_to_string(b: number): string**\
// Copy wbuffer content to string.\
**wbuffer_to_string(b: number): string**

## Strings (UTF-8)
// Convert words to array of numbers.\
// - Input: two thousands five hundreds kg of stones arrived at ten o'clock\
// - Output: [2500, 10]\
**numbers(s: string): array**\
// Convert words to array of numbers represent month.\
// - Input: february and november\
// - Output: [2, 11]\
**months_to_numbers(s: string): array**\
// Insert a string at index.\
**string_insert(source, substring: string; index: number): string**\
// grep a string\
**string_grep(s: string; subs: array of strings): string**\
// Split a string into multiple parts.\
**string_split(s, delimiter: string): array**\
// Find location of substring in a string.\
**string_find(s, sub: string): number**\
// Delete part of a string at index.\
**string_delete(s: string; index, count: number): string**\
// Replace all old with new.\
**string_replace(s, old, new: string): string**\
// Returns uppercase string.\
**string_uppercase(s: string): string**\
// Returns lowercase string.\
**string_lowercase(s: string): string**\
// Replace a string with contents from array\
// Example: string_format('{0} is {1} gold', ['Key', 500]) => Key is 500 gold\
**string_format(s: string; subs: array): string**\
// Returns array of matched string + matched location.\
**string_find_regex(s, regex: string): array**

## Datetime
// Returns system's ticks, in miliseconds.\
**ticks: number**\
// Return current time.\
**dt_now: number**\
// Return year.\
**dt_year_get(dt: number): number**\
// Return month.\
**dt_month_get(dt): number**\
// Return day.\
**dt_day_get(dt): number**\
// Return hour.\
**dt_hour_get(dt): number**\
// Return minute.\
**dt_minute_get(dt): number**\
// Increase dt by number of days.\
**dt_day_add(dt, days: number): number**\
// Increase dt by number of months.\
**dt_month_add(dt, months: number): number**\
// Increase dt by number of years.\
**dt_year_add(dt, years: number): number**\
// Encode date from year, month and day.\
**dt_date_set(year, month, day: number): number**\
// Encode time from hour, minute, second and milisecond.\
**dt_time_set(hour, minute, second, milisecond: number): number**

## File system
// Create new directory.\
**fs_directory_create(path: string)**\
// Delete directory.\
**fs_directory_delete(path: string)**\
// Perform search for directories in certain paths. Returns array of paths.\
**fs_directory_find_all(path: string; is_subdir: boolean)**\
// Check if a directory is exists.\
**fs_directory_exists(path: string): boolean**\
// Read text from file.\
**fs_file_read(filename: string): string**\
// Write text to file. If the file is not exist then create a new file.\
**fs_file_write(filename, text: string)**\
// Perform search for files in certain paths. Returns array of paths.\
// List of attributes:\
// - FA_DIRECTORY\
// - FA_READONLY\
// - FA_NORMAL\
// - FA_ENCRYPTED\
// - FA_COMPRESSED\
// - FA_SYMLINK\
// - FA_SYSFILE\
// - FA_ANYFILE\
**fs_file_find_all(path, mask: string; is_subdir: boolean; attribute: number): array**\
// Check if a file is exists.\
**fs_file_exists(filename: string): boolean**\
// Delete a file.\
**fs_file_delete(filename: string)**\

## Clipboard
// Get text from clipboard.\
**clipboard_get: string**\
// Save content (image, text) from clipboard to a file.\
**clipboard_to_file(filename: string)**

## HTTP requests
// Encode URL element.\
**url_encode(s: string): string**\
// Decode URL element.\
**url_decode(s: string): string**\
// Open an URL using default web browser.\
**url_open(url: string)**\
// Retrieve HTML from URL.\
**url_get(url: string): string**\
// Make a POST request to URL.\
**url_post(url: string; formdata: array): string**\
// Upload a file to URL.\
**url_upload(url: string; formdata: array; field, file: string): string**\
// Check if url query (get, post, etc) is finished.\
**url_is_success(url: string): boolean**\
// Get HTML result from url_get.\
**url_result_get(url: string): string**\
// Extract data from HTML string.\
**url_query(data, xpath: string): array**

## Email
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
**email_is_configured: boolean**

## JSON
// Access a value from JSON string.\
// - json_get('{ a: 5, b: 2 }', 'a') will return 5\
**json_get(json: string; path: string): any**

## Satania-specific functions
// Tells Satania to talk.\
**talk(message: string)**\
// Show a notification at top-left of the screen.\
**notify(message: string)**\
// Show asking dialog.\
// - ask('Are you sure?', ['Yes', 'No']) will show a dialog with 2 options\
**ask(message: string; options: array of string)**\
// Returns result value from ask(), start with 0.\
**answer: number**\
// Run a process by name. Returns the same parameter pass to the function.\
**process_run(process: string): string**\
// Check if a process is running by Satania.\
**process_is_running(process: string): boolean**\
// Returns process's output pipeline.\
**process_result_get(process: string): string**\
// Stop all animations.\
**sprite_animation_stop_all**\
// Load a model (supports X3D, Spine, images, glTF, Cocos2D, Starling) in _data/sprites/current_character_\
**sprite_load(sprite: string)**\
// Set animation's interval in seconds.\
**sprite_animation_speed_set(animation_name: string; total_time: number)**\
// Play an animation by name\
// For skeletal animations, the animations are not override each other so you can play multiple animations at once.\
**sprite_animation_play(animation_name: string; loop: boolean = false)**\
// Returns true if animation is playing.\
**sprite_animation_is_playing(animation_name: string): boolean**\
// Stop an animation.\
**sprite_animation_stop(animation_name: string)**\
// Set default talking animations.\
// _random_script_files is optional, which indicates which script to run when start talking_\
**sprite_animation_talk_set(loop, finish: string; random_script_files: array of strings)**\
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
// Set a flag. Result stores in memory.\
**get(flag: string): any**\
// Get a flag from memory.\
**set(flag: string; value: any)**\
// Load an .evil scheme file in _data/scripts/current_character__. This will also stop the current script.\
**scheme_load(scheme_name: string)**\
// Returns Default Evil Script.\
**scheme_default: string**\
// Delta Time, in seconds.\
**delta_time: number**\
// Play a sound in _sounds_ directory.\
**sound_play(sound_name: string)**\
// Set chat mode:\
// - CHATMODE_CHAT\
// - CHATMODE_SCRIPT: Tell Satania we will process chat messages in script.\
**chat_mode_set(chatmode: number)**\
// Get chat result, from Speech Recognition or from Chat dialog.\
// The chat state will be cleared once this function is called, so make sure to save the results somewhere.\
**chat_result_get: string**