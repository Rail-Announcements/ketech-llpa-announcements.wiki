I'm starting from nothing here.

# File header

Every file starts with 40 bytes which appears to be a header of some form.

This sometimes contains the audio snippet number, as well as some other 4-byte value (typically `FFFF`) before the data begins.

**default/392.SEG**

![image](https://github.com/Rail-Announcements/ketech-llpa-announcements/assets/7406822/19b3e5a0-e34c-4ac9-b12d-18043d1fd29d)

**default/148.SEG**

Notice the inclusion of ` 148` here in the first 4 bytes of the file.

![image](https://github.com/Rail-Announcements/ketech-llpa-announcements/assets/7406822/92bf9469-6193-4c82-9702-9a4ccb5eeecb)

**Male3/13.SEG**

Notice how this file contains `0013`

![image](https://github.com/Rail-Announcements/ketech-llpa-announcements/assets/7406822/9bac4491-93cc-436c-a1bc-1705aa70d710)

## Format

```
0x00 - 0x03           Audio file identifier (not always accurate to naming)
???
```

# Other clues

There are often sections of repeating `AA`, `AB`. I'm under the inclination that this could be silence in the audio?

**Female1/157.seg**

![image](https://github.com/Rail-Announcements/ketech-llpa-announcements/assets/7406822/ae545479-ddf1-4008-ba96-d62f0219c542)
