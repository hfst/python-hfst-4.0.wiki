
  * [[class HfstTransition|HfstTransition#class-hfsttransition]]
    * [[\_\_init\_\_ (self, state, input, output, weight)|HfstTransition#\_\_init\_\_-self-state-input-output-weight]]
    * [[get_input_symbol (self)|HfstTransition#get_input_symbol-self]]
    * [[get_output_symbol (self)|HfstTransition#get_output_symbol-self]]
    * [[get_target_state (self)|HfstTransition#get_target_state-self]]
    * [[get_weight (self)|HfstTransition#get_weight-self]]
    * [[set_weight (self, weight)|HfstTransition#set_weight-self-weight]]
    * [[str (self)|HfstTransition#str-self]]

---

## class HfstTransition

A transition class that consists of a target state, input and output symbols and a a tropical weight.

---

### \_\_init\_\_ (self, state, input, output, weight)

Create an HfstTransition leading to target state `state` with input symbol `input,` output symbol `output` and weight `weight`.
  * `state` Number of the target state.
  * `input` The input string.
  * `output` The output string.
  * `weight` The weight.
Throws: [[hfst.exceptions.EmptyStringException|PackageHfstExceptions#class-emptystringexceptionhfstexception]]

 <nowiki>
    
    transition = hfst.HfstTransition(1, 'foo', 'bar', 0.5)
        
</nowiki>


---

### get_input_symbol (self)

Get the input symbol of the transition.


---

### get_output_symbol (self)

Get the output symbol of the transition.


---

### get_target_state (self)

Get number of the target state of the transition.


---

### get_weight (self)

Get the weight of the transition.


---

### set_weight (self, weight)

Set the weight of the transition to `weight`.
  * `weight` The weight.


---

### \_\_str\_\_ (self)

A string representation of the transition.

Return: "target_state input_symbol output_symbol, weight"

