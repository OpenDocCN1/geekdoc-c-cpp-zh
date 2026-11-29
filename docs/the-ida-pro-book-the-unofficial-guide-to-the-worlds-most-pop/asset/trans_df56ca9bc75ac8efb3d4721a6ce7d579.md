
## IDC 函数 SDK 实现

| IDC 函数 | SDK 实现 |
|---|---|
| GetColor | if (what == EIC_ITEM)<br>    return get_color(ea);<br>else if (what == EIC_FUNC)<br>    return get_func(ea)->color;<br>else if (what == EIC_SEG)<br>    return get_seg(ea)->color;<br>return 0xFFFFFFFF; |
| GetConstBmask | return get_const_bmask(const_id); |
| GetConstByName | return get_const_by_name(name); |
| GetConstCnt | get_const_cnt(const_id, repeatable, buf, sizeof(buf));<br>return qstrdup(buf); |
| GetConstEnum | return get_const_enum(const_id); |
| GetConstEx | return get_const(enum_id, value, serial, bmask); |
| GetConstName | get_const_name(const_id, buf, sizeof(buf));<br>return qstrdup(buf); |
| GetConstValue | return get_const_value(const_id); |
| GetCurrentLine | tag_remove(get_curline(), buf, sizeof(buf));<br>return qstrdup(buf); |
| GetCurrentThreadId | return get_current_thread(); |
| GetCustomDataFormat | return find_custom_data_format(name); |
| GetCustomDataType | return find_custom_data_type(name); |
| GetDebuggerEvent | return wait_for_next_event(wfne, timeout); |
| GetDisasm | generate_disasm_line(ea, buf, sizeof(buf));<br>tag_remove(buf, buf, 0);<br>return qstrdup(buf); |
| GetEntryName | get_entry_name(ordinal, buf, sizeof(buf));<br>return qstrdup(buf); |
| GetEntryOrdinal | return get_entry_ordinal(index); |
| GetEntryPoint | return get_entry(ordinal); |
| GetEntryPointQty | return get_entry_qty(); |
| GetEnum | return get_enum(name); |
| GetEnumCnt | get_enum_cnt(enum_id, repeatable, buf, sizeof(buf));<br>return qstrdup(buf); |
| GetEnumFlag | return get_enum_flag(enum_id); |
| GetEnumIdx | return get_enum_idx(enum_id); |
| GetEnumName | get_enum_name(enum_id, buf, sizeof(buf));<br>return qstrdup(buf); |
| GetEnumQty | return get_enum_qty(); |
| GetEnumSize | return get_enum_size(enum_id); |
| GetEnumWidth | if (enum_id > 0xFF000000)<br>    netnode n(enum_id);<br>    return (n.altval(0xFFFFFFFF) >> 3) & 7;<br>else<br>    return 0; |
| GetEventBptHardwareEa | return get_debug_event()->bpt.hea; |
| GetEventEa | return get_debug_event()->ea; |
| GetEventExceptionCode | return get_debug_event()->exc.code; |
| GetEventExceptionEa | return get_debug_event(t)->exc.ea; |
| GetEventExceptionInfo | return qstrdup(get_debug_event(t)->exc.info); |
| GetEventExitCode | return get_debug_event(t)->exit_code; |
| GetEventId | return get_debug_event(t)->eid; |
| GetEventInfo | return qstrdup(get_debug_event(t)->info); |
| GetEventModuleBase | return get_debug_event(t)->modinfo.base; |
| GetEventModuleName | return qstrdup(get_debug_event(t)->modinfo.name); |
| GetEventModuleSize | return get_debug_event(t)->modinfo.size; |
| GetEventPid | return get_debug_event(t)->pid; |
| GetEventTid | return get_debug_event(t)->tid; |
| GetExceptionCode | exception_t *ev = retrieve_exceptions();<br>return idx_c < ev->size() ? (*ev)[idx].code : 0; |
| GetExceptionFlags | exception_t *ev = retrieve_exceptions();<br>for (exception_t::iterator i = ev->begin(); i != ev->end(); i++)<br>if ((*i).code == code)<br>return (*i).flags;<br>return -1; |
| GetExceptionName | exception_t *ev = retrieve_exceptions();<br>for (exception_t::iterator i = ev->begin(); i != ev->end(); i++)<br>if ((*i).code == code)<br>return new qstring((*i).name);<br>return NULL; |
| GetExceptionQty | return retrieve_exceptions()->size(); |
| GetFchunkAttr | func_t *f = get_func(es);<br>return internal_get_attr(f, attr); |
| GetFchunkReferer | func_t *f = get_fchunk(es);<br>func_parent_iterator f_ipi(f);<br>return n < f->xity ? f->referrers[n] : BADADDR; |
| GetFirstBmask | return get_first_bmask(enum_id, bmask); |
| GetFirstConst | return get_first_const(enum_id, bmask); |
| GetFirstHashKey | netnode n(id).hashstr(buf, sizeof(buf));<br>return qstrdup(buf); |
| GetFirstIndex | return netnode n(id).supset(tag); |
| GetFirstMember | return get_struc_first_offset(get_struc(id)); |
| GetFirstModule | module_info_t modinfo;<br>get_first_module(&modinfo);<br>return modinfo.base; |
| GetFirstStrucIdx | return get_first_struc_idx(); |
| GetFixupTgtDisp | fixup_data_t fd;<br>get_fixup(es, &fd);<br>return fd.displacement; |
| GetFixupTgtOff | fixup_data_t fd;<br>get_fixup(es, &fd);<br>return fd.off; |
| GetFixupTgtSel | fixup_data_t fd;<br>get_fixup(es, &fd);<br>return fd.sel; |
| GetFixupTgtType | fixup_data_t fd;<br>get_fixup(ea, &fd);<br>return fd.type; |
| GetFlags | get_flags(ea); |
| GetFpNum | //*** undocumented function<br>char buf[16];<br>union {float f; double d; long double ld} val;<br>get_many_bytes(ea, buf, len > 16 ? 16 : len);<br>ph_readluc(buf, &val, (len >> 1) - 1);<br>return val; |
| GetFrame | //macro, see GetFunctionAttr |
| GetFrameArgsSize | //macro, see GetFunctionAttr |
| GetFrameVarSize | //macro, see GetFunctionAttr |
| GetFrameRegsSize | //macro, see GetFunctionAttr |
| GetFrameSize | return get_frame_size(get_func(ea)); |
| GetFuncOffset | int flags = GNCL_RECONF \| GNCL_NOCOLOR;<br>get_nice_colored_name(ea, buf, sizeof(buf), flags);<br>return qstrdup(buf); |
| GetFunctionAttr | func_t *f = get_func(ea);<br>return internal_get_attr(f, attr); |
| GetFunctionCnt | return get_func_cnt(get_func(ea), repeatable); |
| GetFunctionFlags | //macro, see GetFunctionAttr |
| GetFunctionName | get_func_name(ea, buf, sizeof(buf));<br>return qstrdup(buf); |
| GetHashLong | netnode n(id).hashval_long(idx); |
| GetHashString | netnode n(id).hashval(idx, buf, sizeof(buf));<br>return qstrdup(buf); |
| GetIdaDirectory | qstrncpy(buf, idaDir(NULL), sizeof(buf));<br>return qstrdup(buf); |
| GetIdbPath | qstrncpy(buf, database_idb, sizeof(buf));<br>return qstrdup(buf); |
| GetInputFile | get_root_filename(buf, sizeof(buf));<br>return qstrdup(buf); |
| GetInputFilePath | RootNode.valstr(buf, sizeof(buf));<br>return qstrdup(buf); |
| GetInputMD5 | uint8_t md5bin[16];<br>char out[1024];<br>char *outp = out;<br>int len = sizeof(out);<br>out[0] = 0;<br>RootNode.supval(RIDCX_MD5, md5bin, sizeof(md5bin));<br>for (int j = 0; j < sizeof(md5bin); j++) {<br>int nbytes = qsnprintf(out, len, "%02X", md5bin[j]);<br>outp += nbytes;<br>len -= nbytes;<br>}<br>return qstrdup(out); |
| GetLastBmask | return get_last_bmask(enum_id); |
| GetLastConst | return get_last_const(enum_id, bmask); |
| GetLastHashKey | netnode n(id).hashlast(buf, sizeof(buf));<br>return qstrdup(buf); |
| GetLastIndex | return netnode n(id).suplast(tag); |
| GetLastMember | return get_struc_last_offset(get_struc(id)); |
| GetLastStructId | return get_last_struct_id(); |
| GetLineNumber | return get_source_lineno(ea); |
| GetLocalType | const type_t *type;<br>const p_list *fields;<br>get_numbered_type(idati, ordinal, &type, &fields,<br>NULL, NULL, NULL);<br>char *name = get_numbered_type_name(idati, ordinal);<br>qstring res;<br>print_type_to_qstring(&res, 0, 2, 40, flags, idati, type,<br>name, NULL, fields, NULL);<br>return qstrdup(res.c_str()); |
| GetLocalTypeName | return qstrdup(get_numbered_type_name(idati, ordinal)); |
| GetLongPtr | if (offset <= 188)<br>return *(int*)(offset + (char*)&inp); |
| GetManualInsn | get_manual_insns(ea, buf, sizeof(buf));<br>return qstrdup(buf); |
| GetManyBytes | uint8_t *out = (uint8_t*)qalloc(size + 1);<br>if (use_dbg)<br>if (dbg && (dbg->may_distrib() \|\| get_process_state() < 0))<br>dbg->read_memory(ea, out, size);<br>else<br>qfree(out);<br>out = NULL;<br>else<br>get_many_bytes(ea, out, size);<br>return out; |
| GetMarkComment | curloc loc; loc.markdesc(slot, buf, sizeof(buf));<br>return qstrdup(buf); |
| GetMarkedPos | curloc loc; return loc.markedpos(&slot); |
| GetMaxLocalType | return get_ordinal_qty(idati); |
| GetMemberComment | tid_t m = get_member(get_struc(id), offset)->idx;<br>netnode n(m).supstr(repeatable ? 1 : 0, buf, sizeof(buf));<br>return qstrdup(buf); |
| GetMemberFlag | return get_member(get_struc(id), offset)->flag; |
| GetMemberName | tid_t m = get_member(get_struc(id), offset)->idx;<br>get_member_name(m, buf, sizeof(buf));<br>return qstrdup(buf); |
| GetMemberOffset | return get_member_by_name(get_struc(id), member_name)->off; |
| GetMemberQty | get_struc(id)->nmember; |
| GetMemberSize | member_t *m = get_member(get_struc(id), offset);<br>return get_member_size(m); |
| GetMemberStrId | tid_t m = get_member(get_struc(id), offset)->idx;<br>return netnode n(m).altval(3) - 1; |
| GetMinSpd | func_t *f = get_func(ea);<br>return f ? get_min_spd_ea(f) : BADADDR; |
