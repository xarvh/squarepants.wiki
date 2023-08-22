```
alias Env = {
   , left as Button
   , right as Button
   , up as Button
   , down as Button
   , menu as Button
   , a as Button
   , b as Button

   , pointer as { x as Float, y as Float }
   , click as Button

   , frameNumber as Int
}

alias Program model = {
    , init as model
    , update as fn Env, @Array Sound, model: model
    , draw as fn Env, model: [Image]
    }
```