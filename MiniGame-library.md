```
alias Program model = {
    , init as model
    , update as fn Env, @Array Sound, model: model
    , draw as fn Env, model: [Image]
    }
```