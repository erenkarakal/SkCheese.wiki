# Welcome to the SkCheese wiki!
# Contents:
- [*Reverted Condition (if not)*](#reverted-condition-if-not)
- [*All True?*](#all-true)
- [*Reverted Boolean*](#reverted-boolean)
- [*Run Function Section*](#run-function-section)
- [*Parsed As Type*](#parsed-as-type)
- [*Tree of List*](#tree-of-list)
- [*Switch Cases*](#switch-cases)
- [*Labels*](#labels)
- [*Futures*](#futures)
- [*Multi-line String*](#multi-line-string)
- [*Wrapped List*](#wrapped-list)
- [*Pairs*](#pairs)
- [*Bitwise Operations*](#bitwise-operations)
- [*Bit at Index*](#bit-at-index)
- [*Hexadecimal / Binary Numbers*](#hexadecimal--binary-numbers)
- [*Evaluate*](#evaluate)
- [*Runtime Warning / Error*](#runtime-warning--error)
- [*Profiler Marker*](#profiler-marker)

## Reverted Condition (if not)
This will revert the result of a condition. If the condition is not met, it will pass. Otherwise, it won't.
```
!(<condition>)
```
```
on join:
  if !(player's gamemode is creative):
    send "You are not in creative mode." to player
```

## All True?
Checks if a list of booleans are all true.
```
%booleans%?
```
```
if player.isSneaking() and player.isSprinting()?:
```
> [!WARNING]
> This is only an example. Do not use skript-reflect for these simple checks Skript can already do.

## Reverted Boolean
Returns the opposite of a boolean, false if it is true, true if it is false.
```
!%boolean%
```
```
set {ability::%player%} to !{ability::%player%}
send "Toggled your ability!" to player
```

## Run Function Section
Runs a function but each parameter will have their own entry. This is good for running functions with a lot of parameters. You can optionally store the return value.
```
(execute|run) function <function name> [and store it in %non literal objects%]
```
```
function add(1: int, 2: int) :: number:
  return {_1} + {_2}
        
set {_result} to function add with arguments:
  1 set to 5
  2 set to 10
broadcast {_result} # 15

# ignore the return value
execute function add:
  1 set to 5
  2 set to 10
```
> [!TIP]
> The order of the parameters don't matter. You can put "2" before "1".

## Parsed As Type
Parses a string as the given type, the difference between this and Skript's parse syntax is the type doesn't have to be hardcoded.
```
%string% parsed as type %non literal classinfo%
```
The following code checks if the user's input is a valid input for {variable}
```
set {_c} to class info of {variable}
set {_new.value} to {_input} parsed as type {_c}
if {_new.value} isn't set:
  send "Please make sure the input is the same type as the old value." to player
  stop
set {variable} to {_new.value}
```

## Tree of List
Recursively returns all indices of a list.
```
set {_var::1} to "a"
set {_var::1::3} to "c"
set {_var::2} to "b"
              
loop tree of {_var::*}:
  send loop-branch       # 1, 2, 1::3
  send {_var::%loop-branch%}  # "a", "b", "c"
```

## Switch Cases
Switch cases in Skript! They are _slightly_ faster than Skript's else-if.
```
switch {_value}:
  case 1:
    broadcast "it is 1"
  case 2:
    broadcast "it is 2"
  default:
    broadcast "it is not 1 or 2"
```

## Labels
Labels allow you to create _checkpoints_ in your code that you can jump to later, they are local to the structure just like local variables. You can't have 2 labels with the same name unless they are in different structures.
```
on load:
  goto "a"
  broadcast "this will not be broadcasted."

  label a
  broadcast "hello!!!"
```

## Futures
Futures allow you to temporarily stop the code until you decide to continue it from another event. They can be used for stuff like waiting for the user to write something in chat and you can allow timeouts as well.
```
...
set {input::%player's uuid%} to a new future with 15 second timeout
send "Please type something in chat." to player
wait for {input::%player's uuid%} and store the result in {_result}

if {_result} isn't set:
  send "You didn't type something within 15 seconds." to player
  stop
send "You typed %{_result}%!" to player

on chat:
  {input::%player's uuid%} is set
  complete {input::%player's uuid%} with message
  delete {input::%player's uuid%}
```

## Multi-line String
Multi-line strings allow you to type a string in multiple lines rather than cram it all in one line. Similar to string builders or triple quotes in Java. These have very little to no performance advantage/disadvantage and purely exist to make your code prettier.
```
new string [joined with %string%] [stored in %object%]
```
```
set {_x} to new string:
  "line 1"
  "line 2"
broadcast {_x}
```

## Wrapped List
Wrapped lists allow you to convert a multi-dimensional list into a single object to be passed in functions. The following code is impossible with vanilla Skript (without doing some black magic).
```
...
set {_a::1::1} to "a"
set {_a::2::1} to "b"
set {_wl} to wrapped {_a::*}
blob({_wl})

function blob(wl: wrappedlist):
  unwrap {_wl} into {_a::*}
  broadcast {_a::1::1}      # "a" 
```

## Pairs
Pairs can be used to store 2 values as 1 value. This can be very useful for returning index - value from a function.  
To create a pair, use the pair function. `pair(value1, value2)`  
You can use `first/second value of %pair%` to get the values back.  
Here is an example leaderboard snippet:  
```
function leaderboard(var: wrappedlist, indices: int) :: pairs:
  unwrap {_var} into {_scores::*}
  set {_indices::*} to sorted indices of {_scores::*} in descending order

  loop {_indices} times:
    add pair({_indices::%loop-value%}, {_scores::%{_indices::%loop-value%}%}) to {_leaderboard::*}
  return {_leaderboard::*}
```
and to use it:
```
set {_lb::*} to leaderboard((wrapped {_scores::*}), 2)
loop {_lb::*}:
  broadcast "%loop-iteration%. %first value of loop-value% - %second value of loop-value%"
```

## Bitwise Operations
You don't need it if you don't know what this is, but if you are still interested, check [this](https://en.wikipedia.org/wiki/Bitwise_operation).\
\
`%number% & %number%` - Bitwise AND\
`%number% | %number%` - Bitwise inclusive OR\
`%number% ^^ %number%` - Bitwise exclusive OR\
`~%number%` - Unary bitwise complement\
\
`%number% << %number%` - Signed left shift\
`%number% >> %number%` - Signed right shift\
`%number% >>> %number%` - Unsigned right shift

## Bit at Index
Gets the bit at the index of a number.
```
[the] %integer%(st|nd|rd|th) bit (in|of) %numbers%
bit %integer% (in|of) %numbers%
```
```
set {_first} to bit 1 of 150
```

## Hexadecimal / Binary Numbers
```
set {_result} to 0xFF - 0xAA
set {_result} to 0b1100 | 0b0011
```

## Evaluate
Runs Skript code from a string as if it was run as an effect command.\
This shouldn't be used in production.
```
eval[uate] %strings% [as %-commandsender%]
```
```
eval "broadcast 2+2"
```

## Runtime Warning / Error
Throws a runtime warning or error.
```
throw runtime warning "This is WARNING."
throw runtime error "This is an error >:("
```

## Profiler Marker
> [!IMPORTANT]
> 
> This feature is exclusive to SkCheese 1.8-beta

SkCheese allows you to place Spark profiler markers in your code, making it easier to find the bottlenecks of your code.\
Profiler markers cannot contain delayed effects such as `wait` and AsyncEffects, since it tempers with the output.
```
on load:
  profiler marker TestA:
    loop 1000000 times:
      set {_i} to sin(cos({_i}) * 5) * 10
      set {_i} to sin(cos({_i}) * 5) * 10
```
<img width="772" height="184" alt="image" src="https://github.com/user-attachments/assets/c2768e3e-71c3-4891-8393-da35ebe50bf5" />
