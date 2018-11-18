Once you have Racket installed and have downloaded this repository you are ready to create some sounds. 

Everything on this page should be typed into the Racket Interactions window. On my install that's the window at the bottom of the screen, on yours it might be on the right. It has a welcome message and a `>` prompt.

```
(kick)
```

...you should hear a kick drum. 

```
(clap)
```

...and now a clap.

```
(kick)(clap)
```

...now you hear the kick and the clap *played at the same time*. That's important to note: any sounds you play will be played at the same time, unless you specify a pause. How do you do that?

```
(kick)(clap)(-1-)(kick)(-1-)(kick)
```
