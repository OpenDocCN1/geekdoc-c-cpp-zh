| IDC Function | SDK Implementation |
| :--- | :--- |
| GetXML | `valu_t res;`
`get_xml(path, &res);`
`return res;` |

| GetXML | `valu_t res;`
`get_xml(path, &res);`
`return res;` |
| GuessType | `guess_type(ea, tbuf, sizeof(tbuf), plist, sizeof(plist));`
`print_type_to_one_line(buf, sizeof(buf), idati, tbuf, NULL, NULL, plist, NULL);`
`return qstrdup(buf);` |
| HideArea | `add_hidden_area(start, end, description, header, footer, color);` |
| HighVoids | `//macro, see SetLongPfm` |
| IdBbyte | `return get_db_byte(ea);` |
| Indent | `//macro, see SetCharPfm` |
| IsBitfield | `return is_bf(enum_id);` |
| IsEventHandled | `return get_debug_event(t) ->handled;` |
| IsFloat | `//IDC variable type query, n/a for SDK` |
| IsLong | `//IDC variable type query, n/a for SDK` |
| IsObject | `//IDC variable type query, n/a for SDK` |
| IsString | `//IDC variable type query, n/a for SDK` |
| IsUnion | `return get_struct(id)->is_union();` |
| ItemEnd | `return get_item_end(ea);` |
| ItemHead | `return get_item_head(ea);` |
| ItemSize | `return get_item_end(ea) - ea;` |
| Jump | `jumpTo(ea);` |
| LineA | `netnode n(ea).supsr(1000 + num, buf, sizeof(buf));`
`return qstrdup(buf);` |
| LineB | `netnode n(ea).supsr(2000 + num, buf, sizeof(buf));`
`return qstrdup(buf);` |
| LoadDebugger | `load_debugger(dbgname, use_remote);` |
| Loadfil | `return add_lilz(name, 0);` |
| LocByName | `return get_name_ea(-1, name);` |
| LocByNameEx | `return get_name_ea(from, name);` |
| LowVoids | `//macro, see SetLongPfm` |
| MK_FP | `return (1seg<<4) + off);` |
| MakeAlign | `doAlign(ea, count, align);` |
| MakeArray | `typeinfo_t ti;`
`flags_t f = get_flags_novalue(ea);`
`get_typeinfo(ea, 0, f, &ti);`
`size_t sz = get_data_size(ea, f, &ti);`
`do_data_ex (ea, f, sz * nitems, ti_tid);` |
| MakeByte | `//macro, see MakeData` |
| MakeCde | `ua_code(ea);` |
| MakeComm | `set_cmt(ea, cmt, false);` |
| MakeData | `do_data_ox(ea, flags, size, tid);` |
| MakeDouble | `//macro, see MakeData` |
| MakeUWord | `//macro, see MakeData` |
| MakeFloat | `//macro, see MakeData` |