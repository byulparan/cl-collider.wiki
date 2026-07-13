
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



  
  

## Register a callback for when a specific node is freed
```cl

(defvar *node*)

(setf *node*
  (play
   (pan2.ar (sin-osc.ar 440 0 .1))))

;; register callback
(on-free *node* (lambda () (uiop:println "free node!")))

;; release node then call callback
(release *node*)
```
Nodes that are freed before registering the on-free callback will not trigger the handler because their lifetime is too short.



