Audio driver notes:

Since I'm using a stock-ish ALSA driver for the audio (it's the one Huawei shipped in one of their kernels), there's been a bit of digging that's needed to be done for it.

Attempting to play back audio with `tinyplay` results in audio not actually being played (frames time out).

It looks like the sound playback sequence requires poking 2, if not 3, other hardware devices before audio will start actually playing back:
- /dev/hifi_misc
- /dev/hi6402_hifi_misc
- /dev/maxim_smartpa_dev

The first is with an ioctl() identified as `HIFI_MISC_IOCTL_USBAUDIO` in kernel/drivers/hisi/hifi_dsp/audio_hifi.h. (Chinese comments aren't terribly useful, but combined with dmesg & strace, the identifiers in the file are still handy.)

```
struct misc_io_sync_param {
  unsigned int para_in_l;
  unsigned int para_in_h;
  unsigned int para_size_in;
  unsigned int para_out_l;
  unsigned int para_out_h;
  unsigned int para_size_out;
};

#define HIFI_MISC_IOCTL_USBAUDIO _IOW('A', 0x7C, struct misc_io_sync_param)
#define GET_LOW32(x) (unsigned int)(((unsigned long long)(unsigned long)(x))&0xffffffffULL)
#define GET_HIG32(x) (unsigned int)((((unsigned long long)(unsigned long)(x))>>32)&0xffffffffULL)
```

Yes, that is what it looks like:
* `para_in_l`, `para_in_h`, `para_out_l`, and `para_out_h` point at the split halves of a pair of user-space
  objects.
* `para_size_in` is the buffer length of the 'in' half of the parameter.
* `para_size_out` is the buffer length of the 'out' half of the parameter.

For this ioctl, the input parameter:
```
enum usbaudio_query_type {
  USBAUDIO_QUERY_INFO = 0,
  USBAUDIO_USB_POWER_RESUME,
  USBAUDIO_MSG_MAX
};

struct usbaudio_ioctl_input {
  unsigned int msg_type;
  unsigned int input1;
  unsigned int input2;
};
```

According to the driver, in this case `kernel/drivers/hisi/hifi_dsp/hifi_lpp.c`, the `input1` and `input2` fields are unused, and a value from `usbaudio_query_type` is placed into `msg_type`.

Regardless of which value is passed in `msg_type`, the ioctl() call seemingly expects an output buffer:

```
struct usbaudio_info {
  unsigned int usbid;
  unsigned int dnlink_rate_table[5];
  int controller_location;
  unsigned short uplink_channels;
  unsigned short dnlink_channels;
  unsigned char name[256];
  int sr_status;
};
```

So, to make the first call that's used:

```
struct usbaudio_info output_buffer;
struct usbaudio_ioctl_input input_buffer;
struct misc_io_sync_param ioctl_buffer;
int hifi_fd = open("/dev/hifi_misc", O_RDWR);

ioctl_buffer.para_in_l = GET_LOW32(&input_buffer);
ioctl_buffer.para_in_h = GET_HIG32(&input_buffer);
ioctl_buffer.para_size_in = sizeof input_buffer;
ioctl_buffer.para_out_l = GET_LOW32(&output_buffer);
ioctl_buffer.para_out_h = GET_HIG32(&output_buffer);
ioctl_buffer.para_size_out = sizeof output_buffer;
input_buffer.msg_type = (unsigned int) USBAUDIO_USB_POWER_RESUME;

ioctl(hifi_fd, HIFI_MISC_IOCTL_USBAUDIO, &ioctl_buffer);
close(hifi_fd);
```

I made the presumption of `USBAUDIO_USB_POWER_RESUME`, since:
* There are only 2 choices.
* The choice of `USBAUDIO_QUERY_INFO` didn't make sense based on the dmesg output. If it had been USBAUDIO_QUERY_INFO, then the code path would have dropped a message `controller state <number>` in the output of dmesg, which wasn't there.

## /dev/hi6402_hifi_misc

There's only one ioctl call implemented here:

```
// Handled ioctls from kernel/drivers/hisi/hi64xx_dsp/hi64xx_hifi_misc.c
#define HI6402_HIFI_MISC_IOCTL_SYNCMSG _IORW('A', 0x91, struct misc_io_sync_param)
```

The structure is the same as defined above, with a pair of in/out pointers and buffer lengths, stored as upper and lower halves of the actual pointer value.

Tracing through `hi64xx_hifi_misc_ioctl`, handling that call, the `in` pointer on misc_io_sync_param appears to point at a buffer opening with a `__u16` type value sourced from `kernel/drivers/hisi/hi64xx_dsp/hi64xx_hifi_interface.h`.

Need to figure out the contents of the buffer, and which calls are invoked here.

----

One decoded.
One partially decoded.
The other, not yet.

----

strace of `vendor.huawei.hardware.audio@2.0-service` while audio is playing:

```
HWMHA:/ # strace -ff -p 527 -e ioctl,openat,close                                                                                                                                                          
strace: Process 527 attached with 18 threads
[pid   933] ioctl(3, BINDER_WRITE_READ <unfinished ...>
[pid   694] ioctl(3, BINDER_WRITE_READ <unfinished ...>
[pid  5228] ioctl(3, BINDER_WRITE_READ <unfinished ...>
[pid   939] ioctl(3, BINDER_WRITE_READ <unfinished ...>
[pid   527] ioctl(3, BINDER_WRITE_READ <unfinished ...>
[pid 12022] ioctl(3, BINDER_WRITE_READ, 0x7929af6338) = 0
[pid 12022] ioctl(3, BINDER_WRITE_READ, 0x7929af53b8) = 0
[pid 12022] ioctl(3, BINDER_WRITE_READ <unfinished ...>
[pid  1556] openat(AT_FDCWD, "/dev/snd/pcmC0D0p", O_RDWR|O_NONBLOCK) = 23
[pid  1556] ioctl(23, SNDRV_PCM_IOCTL_INFO, 0x7929bf31b8) = 0
[pid  1556] ioctl(23, SNDRV_PCM_IOCTL_HW_PARAMS, 0x7929bf2f58) = 0
[pid  1556] ioctl(23, SNDRV_PCM_IOCTL_SW_PARAMS, 0x7929bf2ed0) = 0
[pid  1556] ioctl(23, SNDRV_PCM_IOCTL_SYNC_PTR, 0x792c249d60) = 0
[pid  1556] ioctl(19, _IOC(_IOC_WRITE, 0x41, 0x7c, 0x18), 0x7929bf3018) = 0
[pid  1556] openat(AT_FDCWD, "/proc/device-tree/audio_hw_config/audio_capability/dual_smartpa_support", O_RDONLY) = 24
[pid  1556] close(24)                   = 0
[pid  1556] openat(AT_FDCWD, "/proc/device-tree/audio_hw_config/spk_pa_name", O_RDONLY) = 24
[pid  1556] close(24)                   = 0
[pid  1556] openat(AT_FDCWD, "/proc/device-tree/audio_hw_config/codec_name", O_RDONLY) = 24
[pid  1556] close(24)                   = 0
[pid  1556] openat(AT_FDCWD, "/proc/device-tree/audio_hw_config/multi_mic_enable", O_RDONLY) = 24
[pid  1556] close(24)                   = 0
[pid  1556] ioctl(15, SNDRV_CTL_IOCTL_ELEM_READ, 0x7929bf2d30) = 0
[pid  1556] ioctl(15, SNDRV_CTL_IOCTL_ELEM_WRITE, 0x7929bf2d30) = 0
[pid  1556] ioctl(15, SNDRV_CTL_IOCTL_ELEM_READ, 0x7929bf2d30) = 0
[pid  1556] ioctl(15, SNDRV_CTL_IOCTL_ELEM_WRITE, 0x7929bf2d30) = 0
[pid  1556] ioctl(15, SNDRV_CTL_IOCTL_ELEM_WRITE, 0x7929bf2d30) = 0
[pid  1556] ioctl(15, SNDRV_CTL_IOCTL_ELEM_WRITE, 0x7929bf2d30) = 0
[pid  1556] ioctl(15, SNDRV_CTL_IOCTL_ELEM_WRITE, 0x7929bf2cd0) = 0
[pid  1556] ioctl(15, SNDRV_CTL_IOCTL_ELEM_WRITE, 0x7929bf2cd0) = 0
[pid  1556] ioctl(15, SNDRV_CTL_IOCTL_ELEM_WRITE, 0x7929bf2cd0) = 0
[pid  1556] openat(AT_FDCWD, "/proc/device-tree/audio_hw_config/codec_name", O_RDONLY) = 24
[pid  1556] close(24)                   = 0
[pid  1556] openat(AT_FDCWD, "/proc/device-tree/audio_hw_config/multi_mic_enable", O_RDONLY) = 24
[pid  1556] close(24)                   = 0
[pid  1556] openat(AT_FDCWD, "/dev/hi6402_hifi_misc", O_RDWR) = 24
[pid  1556] ioctl(24, _IOC(_IOC_READ|_IOC_WRITE, 0x41, 0x91, 0x18), 0x7929bf2e78) = 0
[pid  1556] close(24)                   = 0
[pid  1556] ioctl(18, MIXER_READ(18), 0x7929bf30d4) = 0
[pid  1556] ioctl(18, _IOC(0, 0x4d, 0x3, 0), 0) = 0
[pid  1556] openat(AT_FDCWD, "/proc/device-tree/audio_hw_config/spk_pa_name", O_RDONLY) = 24
[pid  1556] close(24)                   = 0
[pid  1556] ioctl(23, SNDRV_PCM_IOCTL_PREPARE, 0xf00) = 0
[pid  1556] ioctl(23, SNDRV_PCM_IOCTL_WRITEI_FRAMES, 0x7929bf3320) = 0
[pid  1556] ioctl(23, SNDRV_PCM_IOCTL_SYNC_PTR, 0x792c249d60) = 0
# repeat the previous 2 lines until audio is finished playing
[pid 12022] <... ioctl resumed> , 0x7929af6338) = 0
[pid 12022] close(23)                   = 0
[pid 12022] ioctl(19, _IOC(_IOC_WRITE, 0x41, 0x7c, 0x18), 0x7929af50c8) = 0
[pid 12022] openat(AT_FDCWD, "/proc/device-tree/audio_hw_config/audio_capability/dual_smartpa_support", O_RDONLY) = 23
[pid 12022] close(23)                   = 0
[pid 12022] openat(AT_FDCWD, "/dev/hi6402_hifi_misc", O_RDWR) = 23
[pid 12022] ioctl(23, _IOC(_IOC_READ|_IOC_WRITE, 0x41, 0x91, 0x18), 0x7929af5268) = 0
[pid 12022] close(23)                   = 0
[pid 12022] ioctl(18, _IOC(0, 0x4d, 0x4, 0), 0) = 0
[pid 12022] openat(AT_FDCWD, "/proc/device-tree/audio_hw_config/spk_pa_name", O_RDONLY) = 23
[pid 12022] close(23)                   = 0
[pid 12022] openat(AT_FDCWD, "/proc/device-tree/audio_hw_config/codec_name", O_RDONLY) = 23
[pid 12022] close(23)                   = 0
[pid 12022] openat(AT_FDCWD, "/proc/device-tree/audio_hw_config/multi_mic_enable", O_RDONLY) = 23
[pid 12022] close(23)                   = 0
[pid 12022] openat(AT_FDCWD, "/dev/hi6402_hifi_misc", O_RDWR) = 23
[pid 12022] ioctl(23, _IOC(_IOC_READ|_IOC_WRITE, 0x41, 0x91, 0x18), 0x7929af4f28) = 0
[pid 12022] close(23)                   = 0
[pid 12022] ioctl(15, SNDRV_CTL_IOCTL_ELEM_WRITE, 0x7929af4d80) = 0
[pid 12022] ioctl(15, SNDRV_CTL_IOCTL_ELEM_WRITE, 0x7929af4d80) = 0
[pid 12022] ioctl(15, SNDRV_CTL_IOCTL_ELEM_WRITE, 0x7929af4d80) = 0
[pid 12022] ioctl(15, SNDRV_CTL_IOCTL_ELEM_READ, 0x7929af4de0) = 0
[pid 12022] ioctl(15, SNDRV_CTL_IOCTL_ELEM_WRITE, 0x7929af4de0) = 0
[pid 12022] ioctl(15, SNDRV_CTL_IOCTL_ELEM_READ, 0x7929af4de0) = 0
[pid 12022] ioctl(15, SNDRV_CTL_IOCTL_ELEM_WRITE, 0x7929af4de0) = 0
[pid 12022] ioctl(15, SNDRV_CTL_IOCTL_ELEM_WRITE, 0x7929af4de0) = 0
[pid 12022] ioctl(15, SNDRV_CTL_IOCTL_ELEM_WRITE, 0x7929af4de0) = 0
[pid 12022] openat(AT_FDCWD, "/proc/device-tree/audio_hw_config/codec_name", O_RDONLY) = 23
[pid 12022] close(23)                   = 0
[pid 12022] openat(AT_FDCWD, "/proc/device-tree/audio_hw_config/multi_mic_enable", O_RDONLY) = 23
[pid 12022] close(23)                   = 0
[pid 12022] openat(AT_FDCWD, "/proc/device-tree/audio_hw_config/spk_pa_name", O_RDONLY) = 23
[pid 12022] close(23)                   = 0
[pid 12022] ioctl(3, BINDER_WRITE_READ, 0x7929af53b8) = 0
```

Unnamed fds in the trace:
3 = /dev/hwbinder
15 = /dev/snd/controlC0
18 = /dev/maxim_smartpa_dev
19 = /dev/hifi_misc

Others are open()'d above as needed.