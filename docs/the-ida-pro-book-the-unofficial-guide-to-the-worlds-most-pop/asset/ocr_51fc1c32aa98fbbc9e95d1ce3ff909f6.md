| IDC Function | SDK Implementation |
| :--- | :--- |
| NextNotTail | return next_not_tail(ea); |
| NextSeg | int n = segs_get_next ea(ea); return getseg (n) ->startEA; |
| OpAlt | set_forced_operand(ea, n, str); |
| OpBinary | op_bin(ea, n); |
| OpChr | op_chr(ea, n); |
| OpDecimal | op_dec(ea, n); |
| OpEnumNum | op_enum(ea, n, enumid, serial); |
| OpFloat | op_flt(ea, n); |
| OpHex | op_hex(ea, n); |
| OpHigh | return op_offset(ea, n, REF_HIGH16, target); |
| OpMop | toggle_bnot(ea, n); |
| OpNumber | op_num(ea, n); |
| OpOctal | op_oct(ea, n); |
| OpOff | if (base == 0xFFFFFFFF) set_offset(ea, n, base); else otype(ea, n); |
| OpOffEx | op_offset(ea, n, reftype, target, base, tdelta); |
| OpSeg | op_seg(ea, n); |
| OpSign | toggle_sign(ea, n); |
| OpStkvar | op_stkvar(ea, n); |
| OpStroffEx | op_stroff(ea, n, &strid, 1, delta); |
| ParseType | qstring in(input); if (in.last() == ';') in += ';'; flags |= PT_TYP; if (flags & PT_NTC) flags |= PT_SIL; else flags &= ~PT_SIL; flags &= ~PT_MOC; get_type_info(ea, &type, fields); parse_decl(idati, in.c_str(), &name, &type, &fields, flags); internal_build_id_typinfo(&result, &type, &fields); |
| ParseTypes | int hti_flags = (flags & 0x70) << 8; if (Flags & hti) hti_flags |= HTI_FIL; parse_types(input, (flags & 2) ? NULL : printer_func, hti_flags); |
| PatchByte | patch(byte(ea, value); |
| PatchDbgByte | if (qthread_same(idc_debthread)) dbg->write_memory(ea, &value, 1); else put_dbg_byte(ea, value); |
| PatchWord | patch_long(ea, value); |
| PatchDword | patch_word(ea, value); |
| PauseProcess | suspend_process(); |
| PopXL | pop_xl(); |
| PrevAddr | return prevaddr(ea); |
| PrevFchunk | return get_prev_chunk(ea)->startEA; |
| PrevFunction | return get_prev_func(ea)->startEA; |
| PrevHead | return prev_head(ea, minea); |