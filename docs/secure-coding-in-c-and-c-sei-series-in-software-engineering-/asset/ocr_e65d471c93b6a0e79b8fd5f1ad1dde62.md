% objdump --dynamic-reloc test-prog
format:  file format elf32-i386

# DYNAMIC RELOCATION RECORDS

| OFFSET | TYPE | VALUE |
|---|---|---|
| 08049bc0 | R_386_GLOB_DAT | __gmon_start__ |
| 08049ba8 | R_386_JUMP_SLOT | __libc_start_main |
| 08049bac | R_386_JUMP_SLOT | strcat |
| 08049bb0 | R_386_JUMP_SLOT | printf |
| 08049bb4 | R_386_JUMP_SLOT | exit |
| 08049bb8 | R_386_JUMP_SLOT | printf |
| 08049bbc | R_386_JUMP_SLOT | strcpy |