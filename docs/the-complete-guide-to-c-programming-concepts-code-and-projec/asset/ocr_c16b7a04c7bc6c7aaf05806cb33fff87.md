```
while True:
    choice = input("Choose an option (1/2/3): ")
    if choice == '1':
        file_path = input("Enter the path of the file to encrypt: ")
        content = read_file(file_path)
        if content is not None:
            shift = int(input("Enter the shift value (key): "))
            encrypted_content = encrypt(content, shift)
            output_file = input("Enter the name of the output file: ")
            write_to_file(output_file, encrypted_content)
    elif choice == '2':
        file_path = input("Enter the path of the file to decrypt: ")
        content = read_file(file_path)
        if content is not None:
            shift = int(input("Enter the shift value (key): "))
            decrypted_content = decrypt(content, shift)
            output_file = input("Enter the name of the output file: ")
            write_to_file(output_file, decrypted_content)
    elif choice == '3':
        print("Exiting the File Encryption Tool.")
```