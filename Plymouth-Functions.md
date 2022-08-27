
# Plymouth Functions

### `FIXME`  I am incomplete

## `SetRefreshFunction();`
Takes in 0 inputs,

Executes its contents at frame update.

Usage:-
> `fun refresh_callback(){ /*Desired code here*/ }`
>
> `SetRefreshFunction(refresh_callback);`

## `SetBootProgressFunction();`
Takes in 2 inputs,

Executes its contents on time tick or boot progress.

Usage:-
> `fun progress_callback(duration, progress){ /*Desired code here*/ }`
>
> `SetBootProgressFunction(progress_callback);`

`duration` is a variable recording time in seconds,

`progress` is a variable recording boot completion between 0.00 and 1.00 where 0 = 0% and 1 = 100%.

## `SetSystemUpdateFunction();`
Takes in 1 input,

Executes its contents on time tick or boot progress.

Usage:-
> `fun system_update_callback(progress){ /*Desired code here*/ }`
>
> `SetSystemUpdateFunction(system_update_callback);`

`duration` is a variable recording time in seconds,

`progress` is a variable recording boot completion between 0.00 and 1.00 where 0 = 0% and 1 = 100%.

## `SetRootMountedFunction();`
Takes in 0 inputs,

Executes its contents when root is mounted.

Usage:-
> `fun root_mount_callback(){ /*Desired code here*/ }`
>
> `SetRootMountedFunction(root_mount_callback);`

## `SetKeyboardInputFunction();`
Takes in 1 input,

Executes its contents when root is mounted.

Usage:-
> `fun key_input_callback(keyboard_input){ /*Desired code here*/ }`
>
> `SetKeyboardInputFunction(key_input_callback);`

`keyboard_input` stores the last key character pressed. 

## `SetUpdateStatusFunction();`
Takes in 1 input,

Executes its contents when root is mounted.

Usage:-
> `fun update_status_callback(new_status){ /*Desired code here*/ }`
>
> `SetUpdateStatusFunction(update_status_callback);`

`new_status` stores the name of last component to initialize.




