
# Plymouth Functions

### `FIXME`  I am incomplete

## `SetRefreshFunction();`
Takes in 0 inputs,

Executes its contents at frame update.

Usage:-
> `fun refresh_callback(){ /*Desired code here*/ }`
>
> `Plymouth.SetRefreshFunction(refresh_callback);`

## `SetBootProgressFunction();`
Takes in 2 inputs,

Executes its contents on time tick or boot progress.

Usage:-
> `fun progress_callback(duration, progress){ /*Desired code here*/ }`
>
> `Plymouth.SetBootProgressFunction(progress_callback);`

`duration` is a variable recording time in seconds,

`progress` is a variable recording boot completion between 0.00 and 1.00 where 0 = 0% and 1 = 100%.

## `SetSystemUpdateFunction();`
Takes in 1 input,

Executes its contents on time tick or boot progress.

Usage:-
> `fun system_update_callback(progress){ /*Desired code here*/ }`
>
> `Plymouth.SetSystemUpdateFunction(system_update_callback);`

`duration` is a variable recording time in seconds,

`progress` is a variable recording boot completion between 0.00 and 1.00 where 0 = 0% and 1 = 100%.

## `SetRootMountedFunction();`
Takes in 0 inputs,

Executes its contents when root is mounted.

Usage:-
> `fun root_mount_callback(){ /*Desired code here*/ }`
>
> `Plymouth.SetRootMountedFunction(root_mount_callback);`

## `SetKeyboardInputFunction();`
Takes in 1 input,

Executes its contents when root is mounted.

Usage:-
> `fun key_input_callback(keyboard_input){ /*Desired code here*/ }`
>
> `Plymouth.SetKeyboardInputFunction(key_input_callback);`

`keyboard_input` stores the last key character pressed. 

## `SetUpdateStatusFunction();`
Takes in 1 input,

Executes its contents when root is mounted.

Usage:-
> `fun update_status_callback(new_status){ /*Desired code here*/ }`
>
> `Plymouth.SetUpdateStatusFunction(update_status_callback);`

`new_status` stores the name of last component to initialize.

## `SetDisplayNormalFunction();`

Takes in 0 inputs,

Execute at normal boot.

Usage:-
> `fun disp_norm_callback(){ /*Desired code here*/ }`
>
> `Plymouth.SetDisplayNormalFunction(disp_norm_callback);`

## `SetDisplayPasswordFunction();`

Takes in 2 inputs,

Execute when boot ask for password say for disk encryption.

Usage:-
> `fun disp_pswd_callback(prompt, bullets){ /*Desired code here*/ }`
>
> `Plymouth.SetDisplayPasswordFunction(disp_pswd_callback);`

`prompt` stores the text that prompts for password

`bullet` is a number that does somthing  `Incomplete`

## `SetDisplayQuestionFunction();`

Takes in 2 inputs,

Execute when boot asks a quetion.

Usage:-
> `fun disp_question_callback(prompt, entry_text){ /*Desired code here*/ }`
>
> `Plymouth.SetDisplayQuestionFunction(disp_question_callback);`

`prompt` stores the text that prompts the question

`entry_text` is the text that does something  `Incomplete`

## `SetDisplayPromptFunction();`

Takes in 3 inputs,

Execute when boot prompts an answer that may be kept a secret.

Usage:-
> `fun disp_prompt_callback(prompt, entry_text, is_secret){ /*Desired code here*/ }`
>
> `Plymouth.SetDisplayPromptFunction(disp_prompt_callback);`

`prompt` stores the text that prompts the question

`entry_text` is the text that does something  `Incomplete`

`is_secret` is true/false variable dictating whether the answer is secret `Incomplete`

## `SetValidateInputFunction();`

Takes in 2 inputs,

Execute some-when. `incomplete`

Usage:-
> `fun validate_input_callback(entry_text, add_text){ /*Desired code here*/ }`
>
> `Plymouth.SetValidateInputFunction(validate_input_callback);`

`entry_text & add_text` are the text that do something  `Incomplete`

## `SetDisplayMessageFunction();`



## `SetHideMessageFunction();`

## `SetQuitFunction();`

Takes 0 input,

Executes at plymouth quit, `Supposedly` 

Usage:-
> `fun quit_callback(){ /*Desired code here*/ }`
>
> `SetQuitFunction(quit_callback);`

## `GetMode();`

Takes 0 input,

Returns a text that stores the display mode that can be 

1. "boot"

2. "shutdown"

3. "reboot"

4. "updates"

5. "system-upgrade"

6. "firmware-upgrade"

7. "unknown"

Usage:- 

`mode = Plymouth.GetMode()`

or 

`if (Plymouth.GetMode() == "boot"){  /-Desired Code Here-/  }`