# Variable characteristics

st_varrename()    st_varrename()    rename Stata variable
st_varptype()     st_varptype()     storage type of Stata variable
                  st_isnumeric()    whether variable is numeric
                  st_isstrvar()     whether variable is string
st_varformat()    st_varformat()    obtain/set format of Stata variable
                  st_varlabel()     obtain/set variable label
                  st_varvaluelabel() obtain/set value label
st_vlexists()     st_vlexists()     whether value label exists
                  st_vdrop()        drop value
                  st_vmap()         map values
                  st_vlsearch()     map text
                  st_vlload()       load value label
                  st_vlmodify()     create or modify value label

# Temporary variables & time-series operators

st_tempname()     st_tempname()     temporary variable name
                  st_tempfilename() temporary filename
st_rservar()      st_rservar()      create time-series op.varname
                  _st_rservar()     same

# Adding & removing variables & observations

st_addobs()       st_addobs()       add observations to Stata dataset
st_addvar()       st_addvar()       add variable to Stata dataset
st_dropvar()      st_dropvar()      drop variables
                  st_dropsbin()     drop specified observations
                  st_dropobsif()    drop selected observations
                  st_keepvar()      keep variables
                  st_keepobs()      keep specified observations
                  st_keepobsif()    keep selected observations
st_update()       st_update()       query/set data-have-changed flag

# Executing Stata commands

stata()           stata()           execute Stata command
st_macroexpand()  st_macroexpand()  expand Stata macros