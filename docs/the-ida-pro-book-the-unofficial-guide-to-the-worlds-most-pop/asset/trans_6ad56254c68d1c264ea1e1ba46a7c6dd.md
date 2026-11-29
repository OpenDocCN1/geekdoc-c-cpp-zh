
## IDC 函数到 SDK 实现的映射

| IDC 函数 | SDK 实现 |
|---|---|
| SetLocalType | if (input == NULL \|\| *input == 0) `del_numbered_type(idati, ordinal);` else `qstring name; qtype type, fields; parse_decl(idati, input, &name, &type, &fields, flags);` if (ordinal == 0) { if (name.empty()) `get_named_type(idati, name.c_str(), NTF_TYPE \| NTF_NOBASE, NULL, NULL, NULL, NULL, &ordinal);` if (!ordinal) `ordinal = alloc_type_ordinal(idati);` `set_numbered_type(idati, value, 0, name.c_str(), type.c_str(), fields.c_str(), NULL, NULL, NULL);` } |
| SetLongPrm | if (offset >= 13 && offset <= 188) `*(int*)(offset + (char*)&inf) = value;` |
| SetManualInsn | `set_manual_insn(ea, insn);` |
| SetMemberComment | `member_t *m = get_member(get_struc(ea), member_offset);` `set_member_cmt(m, comment, repeatable);` |
| SetMemberName | `set_member_name(get_struc(ea), member_offset, name);` |
| SetMemberType | `typeinfo_t mt;` // 调用内部函数，使用 typeid 初始化 mt `int size = get_da_elsize(-1, flag, &mt) * nitems;` `set_member_type(get_struc(id), member_offset, flag, &mt, size);` |
| SetProcessorType | `set_processor_type(processor, level);` |
| SetReg | // 宏，用于 `SetRegEx(ea, reg, value, SR_user);` |
| SetRegEx | `splitSRarea1(ea, str2reg(reg), value, tag, false);` |
| SetRegValue | `regval_t r;` if (`is_reg_integer(name)`) `r.ival = (unsigned int)VarLong(value);` else `memcpy(r.fval, VarFloat(value), 12);` `set_reg_val(name, &r);` |
| SetRemoteDebugger | `set_remote_debugger(hostname, password, portnum);` |
| SetSegAddressing | `set_segm_addressing(get_seg(ea), use32);` |
| SetSegBounds | if (`get_seg(ea)`) { `set_segm_end(ea, endea, flags);` `set_segm_end(ea, startea, flags);` } |
| SetSegClass | `set_segm_class(get_seg(ea), class);` |
| SetSegDefReg | `SetDefaultRegisterValue(get_seg(ea), str2reg(reg), value);` |
| SetSegmentAttr | `segment_t *s = get_seg(segea);` `internal_set_attr(s, attr, value);` `s->update();` |
| SetSegmentType | // 宏，参见 `SetSegmentAttr` |
| SetSelector | `set_selector(sel, value);` |
| SetShortPrm | if (offset >= 13 && offset <= 190) `*(short*)(offset + (char*)&inf) = value;` |
| SetSpDiff | `add_user_stkpt(ea, delta);` |
| SetStatus | `setStat(status);` |
| SetStrucComment | `set_struct_cmt(id, cmt, repeatable);` |
| SetStrucIdx | `set_struc_idx(get_struct(id), index);` |
| SetStrucName | `set_struct_name(id, name);` |
| SetTargetAssembler | `set_target_assembler(asmidx);` |
| SetType | `apply_ccodei(ea, type)` |
| | if (`get_aflags(ea) & AFL_TILCMD`) `set_ti(ea, "", NULL);` |
| SetXML | `set_xml(path, name, value);` |
| Sleep | `qsleep(milliseconds);` |
| StartDebugger | `start_process(path, args, sdir);` |
| StepInto | `step_into();` |
| StepOver | `step_over();` |
| StepUntilRet | `step_until_ret();` |
| StopDebugger | `exit_process();` |
| String5tp | // 宏，参见 `SetCharPrm` |
| Tabs | // 宏，参见 `SetCharPrm` |
| TakeMemorySnapshot | `take_memory_snapshot(only_loader_segs);` |
| TailDepth | // 宏，参见 `SetLongPrm` |
| Tils2Idb | `return til2idb(idx, type_name);` |
| Voids | // 宏，参见 `SetCharPrm` |
| Wait | `autoWait();` |
| Warning | `warning(format, ...);` |
| Word | `return get_full_word(ea);` |
| XrefShow | // 宏，参见 `SetCharPrm` |
| XrefType | 返回内部全局变量的值 |
| | /**** 未记录函数（四个下划线） */<br>/* 返回数据库创建时间戳 */<br>`return RootNode.aliva(RIDX_ALT_TIME);` |
| _call | /**** 未记录函数 */<br>/* `uint32_t _call(uint32_t (*f)())` */<br>/* f 是指向 IDA（而非数据库）地址空间中的指针 */<br>`return (*f)();` |
| _lpoke | /**** 未记录函数 */<br>/* `uint32_t _lpoke(uint32_t *addr, uint32_t val)` */<br>/* addr 是 IDA（而非数据库）地址空间中的地址 */<br>/* 空间。这会修改 IDA 的地址空间，而非数据库的地址空间 */<br>`int32_t old = *addr;`<br>`*addr = val;`<br>`return old;` |
| _peek | /**** 未记录函数 */<br>/* `int32_t _peek(uint8_t *addr)` */<br>/* addr 位于 IDA 的地址空间中 */<br>`return *addr;` |
| _poke | /** 未记录函数<br>// `uint8_t _poke(uint8_t *addr, uint8_t val)`<br>// addr 是 IDA（而非数据库）地址空间中的地址<br>// 空间。这会修改 IDA 的地址空间，而非数据库的地址空间<br>`uint8_t old = *addr;`<br>`*addr = val;`<br>`return old;` |
| time | /** 未记录函数<br>`return _time64(NULL);` |
| add_dref | `add_dref(from, to, drefType);` |
| atoa | `ea2str(ea, buf, sizeof(buf));`<br>`return qstrdup(buf);` |
| atol | `return atol(str);` |
| byteValue | // 宏 |
| del_dref | `del_dref(From, To);` |
| delattr | `VarDelAttr(self, attr);` |
| fclose | `qfclose(handle);` |
| fgetc | `return qfgetc(handle);` |
| filelength | `return qfilelength(handle);` |
| fopen | `return qfopen(file, mode);` |
| form | // 已弃用，参见 `sprintf` |
| fprintf | `qfprintf(handle, format, ...);` |
| fputc | `qfputc(byte, handle);` |
| fseek | `qfseek(handle, offset, origin);` |
| ftell | `return qftell(handle);` |
| get_field_ea | 过于复杂，无法概述 |
| get_nsec_stamp | `return get_nsec_stamp();` |
| getattr | `idc_value_t res;`<br>`VarGetAttr(self, attr, &res);`<br>`return res;` |
| hasattr | `return VarGetAttr(self, attr, NULL) == 0;` |
| hasName | // 宏 |
| hasValue | // 宏 |
| isBin0 | // 宏 |
| isBin1 | // 宏 |
| isChar0 | // 宏 |
| isChar1 | // 宏 |
| isCode | // 宏 |
| isData | // 宏 |
| isDec0 | // 宏 |
| isDec1 | // 宏 |
| isDefArg0 | // 宏 |
| isDefArg1 | // 宏 |
| isEnum0 | // 宏 |
| isEnum1 | // 宏 |
| isExtra | // 宏 |
| isFlow | // 宏 |
| isFop0 | // 宏 |
| isFop1 | // 宏 |
| isHead | // 宏 |
| isHex0 | // 宏 |
| isHex1 | // 宏 |
| isLoaded | // 宏 |
| isOct0 | // 宏 |
| isOct1 | // 宏 |
| isOff0 | // 宏 |
| isOff1 | // 宏 |
| isRef | // 宏 |
| isSeg0 | // 宏 |
| isSeg1 | // 宏 |
| isStkVar0 | // 宏 |
| isStkVar1 | // 宏 |
| isStrOff0 | // 宏 |
| isStrOff1 | // 宏 |
| isTail | // 宏 |
| isUnknown | // 宏 |
| isVar | // 宏 |
| lastattr | `return qstrdup(VarLastAttr(self));` |
| loadfile | `linput_t *li = make_linput(handle);`<br>`file2base(li, pos, ea, ea + size, false);`<br>`unmake_linput(li);` |
| ltoa | 调用内部转换例程 |
| mkdir | `return qmkdir(dirname, mode);` |
| nextattr | `return qstrdup(VarNextAttr(self, attr));` |
| ord | `return str[0];` |
| prevattr | `return qstrdup(VarPrevAttr(self, attr));` |
| print | `qstring qs;`<br>`VarPrint(&qs, arg);`<br>`msg("&s\n", qs.c_str());` |
| readlong | `unsigned int res;`<br>`freadbytes(handle, &res, 4, mostfirst);`<br>`return res;` |
| readshort | `unsigned short res;`<br>`freadbytes(handle, &res, 2, mostfirst);`<br>`return res;` |
| readstr | `ofgets(buf, sizeof(buf), handle);`<br>`return qstrdup(buf);` |
| rename | `return rename(oldname, newname);` |
| rotate_left | `return rotate_left(value, count, nbits, offset);` |
| savefile | `base2file(handle, pos, ea, ea + size);` |
