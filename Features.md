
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




## Resample and Reblock
for now, cl-collider support Reblock and Resample. Currently It's only work in SuperCollider 3.15.0-dev.   
If you'd like to try it out, you'll need to build version 3.15.0-dev yourself.

```cl
;; You should be set *synthdev-version* to 3. default value is 2. 
;; Once some time has passed and the official version 3.15.0 is released and stabilized, I will upgrade to version 3 at that time.
(setf sc::*synthdef-version* 3)
```

```cl
;; For example, this can be used to implement very short feedback loops:

(defsynth delay ((out 0) (block-size 0))
  (reblock block-size)
  (let* ((source (* (decay.ar (impulse.ar 2) 0.1) (white-noise.ar .2)))
	 (local (+ (local-in.ar 2) [source 0]))
	 (local (delay-c.ar local 0.5 (* (expt (mouse-x.kr) 2) .5))))
    (local-out.ar (* (reverse local) (clip (expt (mouse-y.kr) 0.5) 0 0.999)))
    (out.ar out local)))

(synth 'delay :block-size 16)
(synth 'delay :block-size 1)
```


```cl
;; For example, you can use upsampling + filtering to reduce the effects of aliasing:

(defsynth hardsync ((out 0) (upsample 0))
  (resample upsample)
  (let* ((cutoff 18000)
	 (sig (sync-saw.ar (mouse-y.kr 1 1000 2) (mouse-x.kr 100 4000 2))))
    (setf sig (lpf.ar sig cutoff)
	  sig (lpf.ar sig cutoff))
    (out.ar out (dup (* sig .05)))))

;; no upsampling -> lots of aliasing
(synth 'hardsync)
;; watch aliasing disappear with increasing upsampling factors
(synth 'hardsync :upsample 8.0)
```
