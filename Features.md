
## Control Master Volume

cl-collider features volume control functionality similar to SCLang. It provides the following API:

```cl
(sc:volume sc:*s*)
(setf (sc:volume sc:*s*) -10.0)
(sc:mute sc:*s*)
(sc:unmute sc:*s*)
```

1. The unit of volume is dB, ranging from -90.0 to 6.0.
2. The volume API affects buses from channel 0 up to `(server-options-num-output-bus (server-options *s*))`. In other words, when doing multi-channel audio work, (mute *s*) mutes all channels.
