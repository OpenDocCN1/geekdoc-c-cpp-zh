# 9. RGTk2: Widgets Using Data Models

```
add_prompt <- function(obj, prompt = c("prompt", "continue"),
                       set_mark = TRUE)
{
  prompt <- match.arg(prompt)
  prompt <- getOption(prompt)
  end_iter <- obj$getEndIter()
  obj$insert(end_iter$iter, prompt)
  if(set_mark)
  {
    obj$moveMarkByName("start_cmd", end_iter$iter)
    obj$applyTagByName("undesirable", obj$getStartIter()$iter,
                       end_iter$iter)
  }
}
add_prompt(buffer) ## place an initial prompt
```

This helper method writes the output of a command to the text buffer:

```
add_output <- function(obj, output, tag_name = "cmdOutput") {
  end_iter <- obj$getEndIter()
  if(length(output) > 0)
  {
    apply(output, function(i) {
      obj$insertWithTagsByName(end_iter$iter, i, tag_name)
      obj$insert(end_iter$iter, "\n", len=-1)
    })
  }
}
```

We did not arrange to truncate large outputs, but that would be a nice addition. By passing in the tag name, we can specify whether this is normal output or an error message.

This next function uses the start_cmd mark and the end of the buffer to extract the current command. The "regex" is used to parse multiline commands.

```
find_cmd <- function(obj) {
  end_iter <- obj$getEndIter()
  start_iter <- obj$getIterAtMark(start_cmd)
  cmd <- obj$getText(start_iter$iter, end_iter$iter, TRUE)
  regex <- paste("\n", getOption("continue"), "] ", sep = "")
  cmd <- unlist(strsplit(cmd, regex))
  cmd
}
```

The following function takes the current command and evaluates it using the evaluate package. It uses a hack (involving grep!) to distinguish between an incomplete command and a true syntax error.

```
require(evaluate)
eval_cmd <- function(view, cmd) {
  buffer <- view$getBuffer()
  out <- try(evaluate::evaluate(cmd, .GlobalEnv),
```