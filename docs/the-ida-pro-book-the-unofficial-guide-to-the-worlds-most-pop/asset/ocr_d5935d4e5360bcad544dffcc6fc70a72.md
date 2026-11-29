The following notification codes, declared in `processor_t` and discussed in `idp.hpp`, may be hooked by plug-ins that want to intercept calls to various stages of a processor:

+   - **custom_ana** Behaves as a `u_ana`; however, any new instructions must use a `cmd.type` value of 0x8000 or higher.
+   - **custom_emu** Provides emulation for custom instruction types. You may call `(*ph.u_emu)()` if you wish to invoke the processor's existing emulator.
+   - **custom_out** Generates output for custom instructions or provides custom output for existing instructions. You may call `(*ph.u_out)()` if you wish to invoke the processor's out function.
+   - **custom_outop** Outputs a single custom operand. You may call `(*ph.u_outop)(op)` if you wish to invoke the processor's existing outop function.
+   - **custom_mnem** Generates the mnemonic for a custom instruction.

The following code excerpts are from a plug-in that modifies the output of the x86 processor module to replace the leave instruction with a `cya` instruction and to swap the display order for instructions that have two operands (similar to the AT&T-style syntax):

```
```c
int idaapi init(void) {
  if (ph.id != PLFM_386) return PLUGIN_SKIP;
  hook_to_notification_point(HT_IDP, hook, NULL);
  return PLUGIN_KEEP;
}

int idaapi hook(void *user_data, int notification_code, va_list va) {
  switch (notification_code) {
    case processor_t::custom_out: {
      if (cmd.type == NN_leave) { //intercept the leave instruction
        MakeLine(SCOLOR_ON SCOLOR_INSN "cya" SCOLOR_OFF);
        return 2;
      }
      else if (cmd.Op2.type != o_void) {
        //intercept 2 operand instructions
        op_t op1 = cmd.Op1;
        op_t op2 = cmd.Op2;
        cmd.Op1 = op2;
        cmd.Op2 = op1;
        (*ph.u_out)();
        cmd.Op1 = op1;
        cmd.Op2 = op2;
        return 2;
      }
    }
  }
  return 0;
}
```
```