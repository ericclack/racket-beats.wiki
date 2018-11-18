Once you have Racket installed and have downloaded this repository you are ready to create some sounds. 

Open the file `start-here.rkt` first and hit the green Run button, this loads in the code. 

Everything on this page should be typed into the Racket Interactions window. On my install that's the window at the bottom of the screen, on yours it might be on the right. It has a welcome message and a `>` prompt.

Type this:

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
...now you hear the kick and the clap *played at the same time*. 

That's important to note: any sounds you play will be played at the same time, unless you specify a pause. How do you do that?

## Pauses or rests

```
(kick)(clap)(-1-)(kick)(-1-)(kick)
```

...that's a kick and clap, with a beat rest, then a kick, then a beat rest, then finally a kick. 

There are lots of other rests:

```
(-1-) (-1/2-) (-1/4-) (-1/8-) (-1/16-) (-1/32-)
(-1/3-) (-2/3-)
(-1/5-)
```

Or you can define your own like this: `(-pause- 1/9)`

## Loops

You can repeat your beats using some simple functions. Try this:

```
(4-times (kick) (-1-) (clap) (-1-))
```

Notice what happens if you forget the final rest:

```
(4-times (kick) (-1-) (clap) (-1-))
```
...the final beat runs into the next kick and they get played together. 

As well as `(2-times)` `(3-times)` `(4-times)` `(8-times)` you can also repeat any number of times like this:

```(repeat 5 (hh) (-1/4-))```

## Beats per minute 

Change the speed of your patterns with the `bpm` function:

```
(bpm 90)
```