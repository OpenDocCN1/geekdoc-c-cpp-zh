```
| ltc_wild
  first [ let U := boxerlist_next_type vs' in
    match U with
    | ltc_wild
      match T with
      | ?P -> ?Q first [ app_assert t P cont' | fail 3 ]
        | _:?A, _ first [ app_typeclass t cont',
          | app_evar t A cont',
          | fail 3 ]
      end
      | _ match T with (* should test T for unifiability *)
        | U -> ?Q first [ app_assert t U cont' | fail 3 ]
        | _:U, _ first
          | app_typeclass t cont'
          | app_evar t U cont'
          | fail 3 ]
        | ?P -> ?Q first [ app_assert t P cont | fail 3 ]
        | _:?A, _ first
          | app_typeclass t cont
          | app_evar t A cont
          | fail 3 ]
      end
      | fail 2 ]
    | _ match T with
      | ?P -> ?Q first [ app_arg t P v cont'
        | app_assert t P cont
        | fail 3 ]
      | _:Type, _ match type of v with
        | Type first [ cont' (t v)
          | app_evar t Type cont
          | fail 3 ]
        | _ first [ app_evar t Type cont
          | fail 3 ]
      end
      | _:?A, _ let V := type of v in
        match type of V with
        | Prop first [ app_typeclass t cont
          | app_evar t A cont
          | fail 3 ]
        | _ first [ cont' (t v)
          | app_typeclass t cont
          | app_evar t A cont
          | fail 3 ]
        end
      end
    end
    end in
    go t vs.
    (* --TODO: use local function for first ... *)
    (*--old version
```