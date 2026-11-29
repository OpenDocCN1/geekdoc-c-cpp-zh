

## IDC 函数映射

| IDC 函数 | SDK 实现 |
| :--- | :--- |
| `GetMnem` | `ua_mnem(ea, buf, sizeof(buf));`<br>`return qstrdup(buf);` |
| `GetModuleName` | `module_info_t modinfo;`<br>`if (base == 0)`<br>`    get_first_module(&modinfo);`<br>`else`<br>`    modinfo.base = base - 1;`<br>`    get_next_module(&modinfo);`<br>`return qstrdup(modinfo.name);` |
| `GetModuleSize` | `module_info_t modinfo;`<br>`if (base == 0)`<br>`    get_first_module(&modinfo);`<br>`else`<br>`    modinfo.base = base - 1;`<br>`    get_next_module(&modinfo);`<br>`return modinfo.size;` |
| `GetNextBmask` | `return get_next_bmask(enum_id, value);` |
| `GetNextConst` | `return get_next_const(enum_id, value, bmask);` |
| `GetNextFixupEA` | `return get_next_fixup_ea(ea);` |
| `GetNextHashKey` | `netnode n(id).hashnext(idx, buf, sizeof(buf));`<br>`return qstrdup(buf);` |
| `GetNextIndex` | `return netnode n(id).supnext(idx, tag);` |
| `GetNextModule` | `module_info_t modinfo;`<br>`modinfo.base = base;`<br>`get_next_module(&modinfo);`<br>`return modinfo.base;` |
| `GetNextStrucIdx` | `return get_next_struc_idx();` |
| `GetOpType` | `*buf = 0;`<br>`if ( iscode(get_flags_novalue(ea)) )`<br>`    ua_ana0(ea);`<br>`    return cmd.Operands[n].type;` |
| `GetOperandValue` | `使用 ua_ana0 填充指令结构体，然后`<br>`根据 cmd.Operands[n].type 返回相应的值` |
| `GetOpnd` | `*buf = 0;`<br>`if ( iscode(get_flags_novalue(ea)) )`<br>`    ua_outop2(ea, buf, sizeof(buf), n);`<br>`    tag_remove(buf, buf, sizeof(buf));`<br>`    return qstrdup(buf);` |
| `GetOriginalByte` | `return get_original_byte(ea);` |
| `GetPrevBmask` | `return get_prev_bmask(enum_id, value);` |
| `GetPrevConst` | `return get_prev_const(enum_id, value, bmask);` |
| `GetPrevFixupEA` | `return get_prev_fixup_ea(ea);` |
| `GetPrevHashKey` | `netnode n(id).hashprev(idx, buf, sizeof(buf));`<br>`return qstrdup(buf);` |
| `GetPrevIndex` | `return netnode n(id).suprev(idx, tag);` |
| `GetPrevStrucIdx` | `return get_prev_struc_idx(index);` |
| `GetProcessName` | `process_info_t p;`<br>`pid_t pid = get_process_info(idx, &p);`<br>`return qstrdup(p.name);` |
| `GetProcessPid` | `return get_process_info(idx, NULL);` |
| `GetProcessQty` | `return get_process_qty();` |
| `GetProcessState` | `return get_process_state();` |
| `GetReg` | `return getSR(ea, str2reg(reg));` |
| `GetRegValue` | `regval_t r;`<br>`get_reg_val(name, &r);`<br>`if (is_reg_integer(name))`<br>`    return (int)r.ival;`<br>`else`<br>`    //memcpy(result, r.fval, 12);` |
| `GetSegmentAttr` | `segment_t *s = get_seg(segea);`<br>`return internal_get_attr(s, attr);` |
| `GetShortPrm` | `if (offset <= 190)`<br>`    return *(unsigned short*)(offset + (char*)&inf);` |
| `GetSourceFile` | `return qstrdup(get_sourcefile(ea));` |
| `GetSpDiff` | `return get_sp_delta(get_func(ea), ea);` |
| `GetSpd` | `return get_spd(get_func(ea), ea);` |
| `GetString` | `if (len == -1)`<br>`    len = get_max_ascii_length(ea, type, true);`<br>`get_ascii_contents(ea, len, type, buf, sizeof(buf));`<br>`return qstrdup(buf);` |
| `GetStringType` | `return ntohs(n(ea).altval(16) - 1);` |
| `GetStructComment` | `return get_struc_cmt(id, repeatable, buf, sizeof(buf));`<br>`return qstrdup(buf);` |
| `GetStructId` | `return get_struc_by_idx(index);` |
| `GetStructIdByName` | `return get_struc_id(name);` |
| `GetStructIdx` | `return get_struc_idx(id);` |
| `GetStructName` | `get_struc_name(id, buf, sizeof(buf));`<br>`return qstrdup(buf);` |
| `GetStructNextOff` | `return get_struc_next_offset(get_struc(id), offset);` |
| `GetStructPrevOff` | `return get_struc_prev_offset(get_struc(id), offset);` |
| `GetStrucQty` | `return get_struc_qty();` |
| `GetStrucSize` | `return get_struc_size(id);` |
| `GetTestId` | `/// * 未记录，返回内部测试 ID` |
| `GetThreadId` | `return get_thread_id(x);` |
| `GetThreadQty` | `return get_thread_qty();` |
| `GetTinfo` | `//SDK 中没有可比的返回类型，通常使用 get_tinfo` |
| `GetTrueName` | `//宏，参见 GetTrueNameEx` |
| `GetTrueNameEx` | `return qstrdup(get_true_name(from, ea, buf, sizeof(buf)));` |
| `GetType` | `get_ti(ea, tbuf, sizeof(tbuf), ptlist, sizeof(ptlist));`<br>`print_type_to_one_line(buf, sizeof(buf), idati,`<br>`    tbuf, NULL, NULL, ptlist, NULL);`<br>`return qstrdup(buf);` |
| `GetEnum` | `return getn_enum(idx);` |
| `GetVxdFuncName` | `/// * 未记录的函数`<br>`get_vxd_func_name(vxdnum, funcnum, buf, sizeof(buf));`<br>`return qstrdup(buf);` |
| `GetXML` | `valu_t res;`<br>`get_xml(path, &res);`<br>`return res;` |
| `GuessType` | `guess_type(ea, tbuf, sizeof(tbuf), plist, sizeof(plist));`<br>`print_type_to_one_line(buf, sizeof(buf), idati, tbuf, NULL, NULL, plist, NULL);`<br>`return qstrdup(buf);` |
| `HideArea` | `add_hidden_area(start, end, description, header, footer, color);` |
| `HighVoids` | `//宏，参见 SetLongPfm` |
| `IdBbyte` | `return get_db_byte(ea);` |
| `Indent` | `//宏，参见 SetCharPfm` |
| `IsBitfield` | `return is_bf(enum_id);` |
| `IsEventHandled` | `return get_debug_event(t) ->handled;` |
| `IsFloat` | `//IDC 变量类型查询，不适用于 SDK` |
| `IsLong` | `//IDC 变量类型查询，不适用于 SDK` |
| `IsObject` | `//IDC 变量类型查询，不适用于 SDK` |
| `IsString` | `//IDC 变量类型查询，不适用于 SDK` |
| `IsUnion` | `return get_struct(id)->is_union();` |
| `ItemEnd` | `return get_item_end(ea);` |
| `ItemHead` | `return get_item_head(ea);` |
| `ItemSize` | `return get_item_end(ea) - ea;` |
| `Jump` | `jumpTo(ea);` |
| `LineA` | `netnode n(ea).supsr(1000 + num, buf, sizeof(buf));`<br>`return qstrdup(buf);` |
| `LineB` | `netnode n(ea).supsr(2000 + num, buf, sizeof(buf));`<br>`return qstrdup(buf);` |
| `LoadDebugger` | `load_debugger(dbgname, use_remote);` |
| `Loadfil` | `return add_lilz(name, 0);` |
| `LocByName` | `return get_name_ea(-1, name);` |
| `LocByNameEx` | `return get_name_ea(from, name);` |
| `LowVoids` | `//宏，参见 SetLongPfm` |
| `MK_FP` | `return (1seg<<4) + off);` |
| `MakeAlign` | `doAlign(ea, count, align);` |
| `MakeArray` | `typeinfo_t ti;`<br>`flags_t f = get_flags_novalue(ea);`<br>`get_typeinfo(ea, 0, f, &ti);`<br>`size_t sz = get_data_size(ea, f, &ti);`<br>`do_data_ex (ea, f, sz * nitems, ti_tid);` |
| `MakeByte` | `//宏，参见 MakeData` |
| `MakeCde` | `ua_code(ea);` |
| `MakeComm` | `set_cmt(ea, cmt, false);` |
| `MakeData` | `do_data_ox(ea, flags, size, tid);` |
| `MakeDouble` | `//宏，参见 MakeData` |
| `MakeUWord` | `//宏，参见 MakeData` |
| `MakeFloat` | `//宏，参见 MakeData` |
| `MakeFrame` | `func_t *f = get_func(ea);`<br>`set_frame_size(f, lvsize, frregs, argsize);`<br>`return f->frame;` |
| `MakeFunction` | `add_func(start, end);` |
| `MakeLocal` | `func_t *f = get_func(ea);`<br>`if (*location != '[')`<br>`    add_regvar(f, start, end, location, name, NULL);`<br>`else`<br>`    struct_t *fr = get_frame(f);`<br>`    int start = f->frsize + offset;`<br>`    if (get_member(fr, start))`<br>`        set_member_name(fr, start, name);`<br>`    else`<br>`        add_struc_member(fr, name, start, 0x4000, 0, 1);` |
| `MakeNameEx` | `set_name(ea, name, flags);` |
| `MakeOword` | `//宏，参见 MakeData` |
| `MakePackReal` | `//宏，参见 MakeData` |
| `MakeQword` | `//宏，参见 MakeData` |
| `MakePptCmt` | `set_cmt(ea, cmt, true);` |
| `MakeStr` | `int len = endea - 1 ? 0 : endea - ea;`<br>`make_ascii_string(ea, len, current_string_type);` |
| `MakeStructEx` | `netnode n(strname);`<br>`nodeidx_t idx = nodeidx_t(n);`<br>`if (sizer == -1)`<br>`    do_data_ex(ea, FF_STRU, size, idx);`<br>`else`<br>`    size_t sz = get_struc_size(get_struc(idx));`<br>`    do_data_ex(ea, FF_STRU, sz, idx);` |
| `MakeTbyte` | `//宏，参见 MakeData` |
| `MakeUnkn` | `do_unknown(ea, flags);` |
| `MakeUnknown` | `do_unknown_range(ea, size, flags);` |
| `MakeVar` | `doVar(ea);` |
| `MakeWord` | `//宏，参见 MakeData` |
| `MarkPosition` | `curloc loc;`<br>`loc.ea = ea; loc.lnum = 1; loc.x = x; loc.y = y;`<br>`loc.mark(slot, NULL, comment);` |
| `MaxEA` | `//宏，参见 GetLongPrm` |
| `Message` | `msg(format, ...);` |
| `MinEA` | `//宏，参见 GetLongPrm` |
| `MoveSegm` | `return move_segm(get_seg(ea), to, flags);` |
| `Name` | `return qstrdup(get_name(-1, ea, buf, sizeof(buf)));` |
| `NameEx` | `return qstrdup(get_name(from, ea, buf, sizeof(buf)));` |
| `NextAddr` | `return nextaddr(ea);` |
| `NextFchunk` | `return funcs->getn_area(funcs->get_next_area(ea))->startEA;` |
| `NextFuncChunk` | `func_tail_iterator_t fti(get_func(funcs), tailca);`<br>`return fti.next() ? fti.chunk().startEA : -1;` |
| `NextFunction` | `return get_next_func(ea)->startEA;` |
| `NextHead` | `return next_head(ea, maxea);` |

