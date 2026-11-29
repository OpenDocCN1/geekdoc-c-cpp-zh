```
#endif
_app_ct_d char ctMSG[] = "CT!\\n";
void main(void) {
    struct k_mem_partition *enc_parts[] = {
    #if Z_LIBC_PARTITION_EXISTS
        &z_libc_partition,
    #endif
        &enc_part, &red_part, &blk_part
    };
    struct k_mem_partition *pt_parts[] = {
    #if Z_LIBC_PARTITION_EXISTS
        &z_libc_partition,
    #endif
        &user_part, &red_part
    };
    k_tid_t tPT, tENC, tCT;
    int ret;
    fBUFIN = 0; /* clear flags */
    fBUFOUT = 0;
    /* enigma set up ... */
    calc_rev_wheel((BYTE *) &W1, (BYTE *)&W1R);
    calc_rev_wheel((BYTE *) &W2, (BYTE *)&W2R);
    calc_rev_wheel((BYTE *) &W3, (BYTE *)&W3R);
    IW1 = 0;
    IW2 = 0;
    IW3 = 0;
    /* end of enigma setup ... */
    k_thread_access_grant(k_current_get(), &allforone);
    /* create an enc thread, init the memory domain and add
partitions
```