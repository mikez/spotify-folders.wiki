# Windows support

There is no native Windows support at this time. That said, several have successfully run the code like so:

1. **Install [Cygwin](https://en.wikipedia.org/wiki/Cygwin)**. Or a similar POSIX-compatible environment.<br>(The app currently requires `grep`, `xargs`, and pipes.)

2. **Determine your persistent cache path.** In the Spotify app, check `Settings -> Offline storage location`.<br>(For example: `C:\Users\USER\AppData\Local\Spotify\Storage`.)

3. **Run.**
```sh
python folders.py --cache C:\Users\USER\AppData\Local\Spotify\Storage
```
(Replace the example path with the path you found in step 2.)

---

For more information, see [this thread](https://github.com/mikez/spotify-folders/issues/6#issuecomment-1114093806).