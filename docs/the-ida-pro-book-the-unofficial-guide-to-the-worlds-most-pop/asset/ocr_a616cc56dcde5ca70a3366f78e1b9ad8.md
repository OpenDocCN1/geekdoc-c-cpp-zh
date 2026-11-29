| IDC Function | SDK Implementation |
|---|---|
| GetProcessQty | return get_process_qty(); |
| GetProcessState | return get_process_state(); |
| GetReg | return getSR(ea, str2reg(reg)); |
| GetRegValue | regval_t r;<br>get_reg_val(name, &r);<br>if (is_reg_integer(name))<br>    return (int)r.ival;<br>else<br>    //memcpy(result, r.fval, 12); |
| GetSegmentAttr | segment_t *s = get_seg(segea);<br>return internal_get_attr(s, attr); |
| GetShortPrm | if (offset <= 190)<br>    return *(unsigned short*)(offset + (char*)&inf); |
| GetSourceFile | return qstrdup(get_sourcefile(ea)); |
| GetSpDiff | return get_sp_delta(get_func(ea), ea); |
| GetSpd | return get_spd(get_func(ea), ea); |
| GetString | if (len == -1)<br>    len = get_max_ascii_length(ea, type, true);<br>get_ascii_contents(ea, len, type, buf, sizeof(buf));<br>return qstrdup(buf); |
| GetStringType | return ntohs(n(ea).altval(16) - 1); |
| GetStructComment | return get_struc_cmt(id, repeatable, buf, sizeof(buf));<br>return qstrdup(buf); |
| GetStructId | return get_struc_by_idx(index); |
| GetStructIdByName | return get_struc_id(name); |
| GetStructIdx | return get_struc_idx(id); |
| GetStructName | get_struc_name(id, buf, sizeof(buf));<br>return qstrdup(buf); |
| GetStructNextOff | return get_struc_next_offset(get_struc(id), offset); |
| GetStructPrevOff | return get_struc_prev_offset(get_struc(id), offset); |
| GetStrucQty | return get_struc_qty(); |
| GetStrucSize | return get_struc_size(id); |
| GetTestId | ///* undocumented, returns internal testid |
| GetThreadId | return get_thread_id(x); |
| GetThreadQty | return get_thread_qty(); |
| GetTinfo | //no comparable return type in SDK, generally uses get_tinfo |
| GetTrueName | //macro, see GetTrueNameEx |
| GetTrueNameEx | return qstrdup(get_true_name(from, ea, buf, sizeof(buf))); |
| GetType | get_ti(ea, tbuf, sizeof(tbuf), ptlist, sizeof(ptlist));<br>print_type_to_one_line(buf, sizeof(buf), idati,<br>    tbuf, NULL, NULL, ptlist, NULL);<br>return qstrdup(buf); |
| GetEnum | return getn_enum(idx); |
| GetVxdFuncName | ///* undocumented function<br>get_vxd_func_name(vxdnum, funcnum, buf, sizeof(buf));<br>return qstrdup(buf); |