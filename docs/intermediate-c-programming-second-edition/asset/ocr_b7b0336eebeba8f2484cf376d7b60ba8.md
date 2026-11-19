```
{
    return cleanup(fptr, img); // freed fails
}
char onebyte;
if (fread(& onebyte, sizeof(char), 1, fptr) != 0)
{
    // the file still has data, something is wrong
    return cleanup(fptr, img);
}
// everything successful
fclose(fptr);
return img;
}
// save an image to a file
int BMP_save(const BMP_Image *img, const char *filename)
{
    FILE *fptr = NULL;
    fptr = fopen(filename, "w");
    if (fptr == NULL) { return 0; }
    // write the header first
    if (fwrite(& (img -> header), sizeof(BMP_Header), 1, fptr) != 1)
    {
        // fwrite fails
        fclose(fptr);
        return 0;
    }
    if (fwrite(img -> data, sizeof(char), img -> data_size,
        fptr) != (img -> data_size))
    {
        // fwrite fails
        fclose(fptr);
        return 0;
    }
    // everything successful
    fclose(fptr);
    return 1;
}
void BMP_destroy(BMP_Image *img)
{
    free(img -> data);
    free(img);
}
```

Section 18.3 describes a structure that has a pointer as an attribute. That section explained the need to call `fread` or `fwrite` twice: once for the attributes that are not pointers and the second time for the pointer attribute. The functions `BMP_open` and `BMP_save` show how to handle an attribute (`data`) that is a pointer.