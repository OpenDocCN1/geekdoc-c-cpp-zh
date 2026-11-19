```
{
	int ret;

	NSString* nssPasscode = [[NSString alloc] initWithCString:passcode];
	NSData* nssPasscode = [nssPasscode
	dataUsingEncoding:NSUTF8StringEncoding];

	ret = MKBUnlockDevice(nssPasscode, 0);
	printf("MKBUnlockDevice returned %d\n", ret);

	ret = MKBGetDeviceLockState();
	printf("MKBGetDeviceLockState returned %d\n", ret);
}
```

```
void get_state()
{
	int ret;

	ret = MKBDeviceUnlockedSinceBoot();
	printf("MKBDeviceUnlockedSinceBoot returned %d\n", ret);

	ret = MKBGetDeviceLockState();
	printf("MKBGetDeviceLockState returned %d\n", ret);
}
```

```
int main(int argc, char *argv[])
{
	char c;
	int i, mode = 0;
	char* passcode = NULL;
	int ret;

	while ((c = getopt(argc, argv, "p:B")) != EOF) {
		switch (c) {
		case 'p': // Try given passcode
			mode = 1;
			passcode = strdup(optarg);
			break;

		case 'B': // brute force mode
			mode = 2;
			break;

		default:
			usage(argv[0]);
		}
	}
```

```
NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];

switch (mode) {
```