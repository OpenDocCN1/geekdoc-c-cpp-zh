

| IDC 功能 | SDK 实现 |
|---|---|
| AppCall | //nargs 是紧随类型之后的参数数量<br>//args 是紧随类型之后的 args 的 idc_value_t[] 数组<br>idc_value_t result;<br>if (type.vtype == VT_LONG && type.num == 0)<br>appCall(ea, 0, NULL, NULL, nargs, args, &result);<br>else<br>idc_value_t val, fields;<br>internal_parse_type(&type, &val, &fields);<br>appCall(ea, 0, &val, &fields, nargs, args, &result); |
| AppendFChunk | append_func_tail(get_func(func_ea), ea1, ea2); |
| ApplySig | plan_to_apply_idsign(name); |
| AskAddr | ea_t addr = defval;<br>askaddr(&addr, "%s", prompt);<br>return addr; |
| AskFile | return qstrdup(askfile_c(forsave, mask, "%s", prompt)); |
| AskIdent | return qstrdup(askident(defval, "%s", prompt)); |
| AskLong | sval_t val = defval;<br>asklong(&val, "%s", prompt);<br>return val; |
| AskSeg | sel_t seg = defval;<br>askseg(&seg, "%s", prompt);<br>return seg; |
| AskSelector | return ask_selector(sel); |
| AskStr | return qstrdup(askstr(HS7_CMT, defval, "%s", prompt)); |
| AskVN | return askvn_c(defval, "%s", prompt); |
| AttachProcess | return attach_process(pid, event_id); |
| AutoMark | //宏，参见 AutoMark2 |
| AutoMark2 | auto_mark_range(start, end, quiettype); |
| AutoShow | //宏，参见 SetCharPrm |
| AutoUnmark | //*** 未记录文档的函数<br>autoUnmark(start, end, type); |
| Batch | ::batch = batch; |
| BeginEA | //宏，参见 GetLongPrm |
| BeginTypeUpdating | return begin_type_updating(utp); |
| Byte | return get_full_byte(ea); |
| CanExceptionContinue | return get_debug_eventf(~can_cont); |
| ChangeConfig | internal_change_config(line); |
| CheckBpt | check_bpt(ea); |
| Checkpoint | //*** 未记录文档的函数 |
| ChooseFunction | return choose_func(ea, -1)->startEA; |
| CleanUpAppCall | return cleanup_appcall(0) != 0; |
| CmtIndent | //宏，参见 SetCharPrm |
| CommentEx | get_cmt(ea, repeatable, buf, sizeof(buf));<br>return qstrdup(buf); |
| Comments | //宏，参见 SetCharPrm |
| Compile | //CompileEx(file, 1) 的宏 |
| CompileEx | if (isfile)<br>CompileEx(input, CPL_DEL_MACROS \| CPL_USE_LABELS,<br>errbuf, sizeof(errbuf));<br>else<br>CompileLineEx(input, errbuf, sizeof(errbuf)); |
| CreateArray | qsnprintf(buf, sizeof(buf), "%s_id_array_%s", name, name);<br>netnode n(buf, 0, true);<br>return (nodeidx_t)n; |
| DbgByte | if (dbg && (dbg->may_disturb() \|\| get_process_state() < 0))<br>uint8_t b;<br>dbg->read_memory(ea, &b, sizeof(b));<br>return b; |
| DbgDword | if (dbg && (dbg->may_disturb() \|\| get_process_state() < 0))<br>uint32_t d;<br>dbg->read_memory(ea, &d, sizeof(d));<br>return d; |
| DbgQword | if (dbg && (dbg->may_disturb() \|\| get_process_state() < 0))<br>uint64_t q;<br>dbg->read_memory(ea, &q, sizeof(q));<br>return q; |
| DbgRead | if (dbg && (dbg->may_disturb() \|\| get_process_state() < 0))<br>uint8_t *buf = (uint8_t*) qalloc(len);<br>dbg->read_memory(ea, buf, len);<br>return buf; |
| DbgWord | if (dbg && (dbg->may_disturb() \|\| get_process_state() < 0))<br>uint16_t w;<br>dbg->read_memory(ea, &w, sizeof(w));<br>return w; |
| DbgWrite | if (dbg && (dbg->may_disturb() \|\| get_process_state() < 0))<br>dbg->write_memory(ea, data, data 的长度); |
| DecodeInstruction | ua_ana0(ea);<br>return cmd; |
| DefineException | return define_exception(code, name, desc, flags); |
| DelArrayElement | netnode n(id).supdel(idx, tag); |
| DelBpt | del_bpt(ea); |
| DelCodeXref | del_cref(from, to, undef); |
| DelConstEx | del_const(enum_id, value, serial, bmask); |
| DelEnum | del_enum(enum_id); |
| DelExtlnA | netnode n(ea).supdel(n + 1000); |
| DelExtlnB | netnode n(ea).supdel(n + 2000); |
| DelFixup | del_fixup(ea); |
| DelFunction | del_func(ea); |
| DelHashElement | netnode n(id);<br>n.hashdel(idk); |
| DelHiddenArea | del_hidden_area(ea); |
| DelHotkey | del_idc_hotkey(hotkey); |
| DelLineNumber | del_source_linnum(ea); |
| DelSeg | del_seg(ea, flags); |
| DelSelector | del_selector(sel); |
| DelSourceFile | del_sourcefile(ea); |
| DelStkPkt | del_stkptr(get_func(func_ea), ea); |
| DelStruc | del_struc(get_struc(id)); |
| DelStrucMember | del_struc_member(get_struc(id), offset); |
| DelXML | del_xml(path); |
| DeleteAll | while ( get_segm_qty() )<br>del_segm(getnseg(0), 0);<br>flags=disable_ifs(inf_omfEA);<br>flagsetable(inf_omfEA, 0xFFFFFFFF); |
| DeleteArray | netnode n(id).kill(); |
| Demangle | demangle_name(buf, sizeof(buf), name, disable_mask);<br>return qstrdup(buf); |
| DetachProcess | detach_process(); |
| Dfirst | return get_first_dref_from(from); |
| DfirstB | return get_first_dref_to(to); |
| Dnext | return get_next_dref_from(from, current); |
| DnextB | return get_next_dref_to(to, current); |
| Dword | return get_full_long(ea); |
| EnableBpt | enable_bpt(ea, enable); |
| EnableTracing | if ( trace_level == 0 )<br>return enable_step_trace(enable);<br>else if (trace_level == 1)<br>return enable_insn_trace(enable);<br>else if (trace_level == 2)<br>return enable_func_trace(enable); |
| EndTypeUpdating | end_type_updating(utp); |
| Eval | idc_value_t v;<br>calcexpr(-1, expr, &v, errbuf, sizeof(errbuf)); |
| Exec | call_system(command); |
| ExecIDC | char fname[16];<br>uint32_t fnum = globalCount++; //围绕 globalCount 的互斥<br>qsnprintf(fname, sizeof(fname), "__idc_execd%d", fnum);<br>uint32_t len;<br>len = qsnprintf(NULL, 0, "static %s() {\n%s\n}", fname, input);<br>char *func = (char*)qalloc(len);<br>qsnprintf(func, len, "static %s() {\n%s\n}", fname, input);<br>ExecuteLine(func, fname, NULL, 0, NULL, NULL, err, sizeof(err));<br>globalCount--; //围绕 globalCount 的互斥<br>qfree(func); |
| Exit | qexit(code); |
| ExtLnA | netnode n(ea).supset(n + 1000, line);<br>setFlbits(ea, FF_LINE); |
| ExtlnB | netnode n(ea).supset(n + 2000, line);<br>setFlbits(ea, FF_LINE); |
| Fatal | error(format, ...); |
| FindBinary | ea_t endea = (flag & SEARCH_DOWN) ? inf.maxEA : inf.minEA;<br>return find_binary(ea, endea, str, getDefaultRadix(), flag); |
| FindCode | return find_code(ea, flag); |
| FindData | return find_data(ea, flag); |
| FindExplored | return find_defined(ea, flag); |
| FindFuncEnd | func_t *f;<br>find_func_bounds(ea, &f, FIND_FUNC_DEFINE);<br>return f->endEA; |
| FindImmediate | return find_imm(ea, flag, value); |
| FindSelector | return find_selector(val); |
| FindText | return find_text(ea, y, x, str, flag); |
| FindUnexplored | return find_unknown(ea, flag); |
| FindVoid | return find_void(ea, flag); |
| FirstFuncFchunk | return get_func(func_ea)->startEA; |
| FirstSeg | return getnseg(0)->startEA; |
| ForgetException | excvec_t *ev = retrieve_exceptions();<br>for (excvec_t::iterator i = ev->begin(); i != ev->end(); i++)<br>if ((*i).code == code)<br>{<br>ev->erase(i);<br>return store_exceptions();<br>}<br>return 0; |
| GenCallGdl | gen_simple_call_chart(outfile, "Building graph", title, flags); |
| GenFuncGdl | func_t *f = get_func(ea);<br>gen_flow_graph(outfile, title, f, ea1, ea2, flags); |
| GenerateFile | gen_file(type, file_handle, ea1, ea2, flags); |
| GetArrayElement | netnode n(idx);<br>if (tag == 'A') return n.altval(idx);<br>else if (tag == 'S')<br>n.supstr(idx, buf, sizeof(buf));<br>return qstrdup(buf); |
| GetArrayId | qsnprintf(buf, sizeof(buf), "$ idc_array %s", name);<br>netnode n(buf);<br>return (nodeidx_t)n; |
| GetBmaskCnt | get_bmask_cnt(enum_id, bmask, repeatable, buf, sizeof(buf));<br>return qstrdup(buf); |
| GetBmaskName | get_bmask_name(enum_id, bmask, buf, sizeof(buf));<br>return qstrdup(buf); |
| GetBptAttr | bpt_t bpt;<br>if (get_bpt(ea, &bpt) == 0) return 0;<br>if (bpattr == BPTATTR_EA) return bpt.ea;<br>else if (bpattr == BPTATTR_SIZE) return bpt.size;<br>else if (bpattr == BPTATTR_TYPE) return bpt.type;<br>else if (bpattr == BPTATTR_COUNT) return bpt.pass_count;<br>else if (bpattr == BPTATTR_FLAGS) return bpt.flags;<br>else if (bpattr == BPTATTR_COND) return qstrdup(bpt.condition); |
| GetBptEA | bpt_t bpt;<br>return get_bpt(n, &bpt)? bpt.ea : -1; |
| GetBptQty | return get_bpt_qty(); |
| GetCharPrm | if (offset <= 191)<br>return *((unsigned char*)(offset + (char*)&inf)); |

