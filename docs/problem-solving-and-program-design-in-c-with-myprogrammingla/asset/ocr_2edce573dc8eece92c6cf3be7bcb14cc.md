| Example | Text File IO | Binary File IO | Purpose |
| :--- | :--- | :--- | :--- |
| 5 | `for (i = 0; i < MAX; ++i)
    fscanf(doub_txt_inp,
    "%lf", &nums[i]);` | `fread(nums, sizeof(double),
    MAX, doub_bin_inp);` | Fill array nums with type double values from input file. |
| 6 | `for (i = 0; i < MAX; ++i)
    fprintf(doub_txt_out,
    "%s\n", nums[i]);` | `fwrite(nums, sizeof(double),
    MAX, doub_bin_out);` | Write contents of array nums to output file. |
| 7 | `n = 0;
for (status =
     fscanf(doub_txt_inp,
            "%lf", &data);
     status != EOF &&
     n < MAX;
     status =
     fscanf(doub_txt_inp,
            "%lf", &data));
     nums[n++] = data;` | `n = fread(nums,
            sizeof(double),
            MAX, doub_bin_inp);` | Fill nums with data until EOF encountered, setting n to the number of values stored. |
| 8 | `fclose(plan_txt_inp);
fclose(plan_txt_outp);
fclose(doub_txt_inp);
fclose(doub_txt_outp);` | `fclose(plan_bin_inp);
fclose(plan_bin_out);
fclose(doub_bin_inp);
fclose(doub_bin_out);` | Close all input and output files. |