The implementation of the HTTP server callback `HTTPS_ValRx()` is described in the Listing 8-6.

```
CPU_BOOLEAN  HTTPS_ValRx( CPU_CHAR  *p_var,
                          CPU_CHAR  *p_val)
{
  CPU_INT16U   cmp_str;
  CPU_BOOLEAN  ret_val;


  ret_val = DEF_FAIL;


  cmp_str = Str_Cmp((CPU_CHAR *)p_var,
                    (CPU_CHAR *)HTML_LED_INPUT_NAME);                                   (1)

  if (cmp_str == 0) {
      cmp_str = Str_Cmp((CPU_CHAR *)p_var,
                        (CPU_CHAR *)HTML_LED1_TOGGLE_INPUT_VALUE);                    /* Toggle LED 1. */   (2)

      if (cmp_str == 0) {
          LED_Toggle(LED1);
          ret_val = DEF_OK;
      }
  }

  cmp_str = Str_Cmp((CPU_CHAR *)p_var,
                    (CPU_CHAR *)HTML_LED2_TOGGLE_INPUT_VALUE);                        /* Toggle LED 2. */   (3)

  if (cmp_str == 0) {
      LED_Toggle(LED2);
      ret_val = DEF_OK;
  }


  return (ret_val);
}
```

# Listing 8-6 HTTPS_ValRx()

LS-6(1) This function is written to handle multiple inputs. The first argument *p_var determines which type of variable is entered by checking its name. In this example, the only valid name to check is 'LED'.