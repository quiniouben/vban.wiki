# Introduction

This project was started as simplistic proof of concept implementation of the [vban protocol](https://www.vb-audio.com/Voicemeeter/vban.htm) under linux.

It is maintained at a quite slow rate, because it is a spare time project.

With time, it seems that some people found it useful and some eventually started their own complementary tools (see [Links](#Links) section below).

This wiki's first intent is to have a flexible way to give some news and communicate with interested people. I will try to put some more useful infos too. If necessary, it will evolve to something more structured, eventually using the GitHub Projects feature.

# Important and latest news

* **2018-10-03:** Added vban_sendtext, allowing, for instance, remote control of VoiceMeeter
* **2018-05-11:** A few improvements about latency in alsa and jack backends

# Future

We have some ideas of improvements and new features. Don't hesitate to participate and propose yours (opening an issue is perfect) or give a feedback on proposals here.

## Improvements

* vban_send_text: allow piping from stdin
* implement jack backend for vban_emitter
* have better latency control for vban_emitter
* make the jack auto connect optional and better manage the jack daemon startup / stop
* improve log messages for all levels

## Ideas

* vban_to_midi / vban_from_midi: similar to receptor and emitter but for midi
* config file configuration, with multistream possibilities
* pulseaudio native sink / source implementations

# Links

* [VBAN protocol page](https://www.vb-audio.com/Voicemeeter/vban.htm)
* [VBAN-manager](https://github.com/VBAN-manager/VBAN-manager): VBAN Manager is a simple web interface to manage VBAN for Linux
* [vban-squeeze](https://github.com/markusbuschhoff/vban-squeeze): play VBAN streams on your Squeeze devices
* [vban2pipe](https://github.com/004helix/vban2pipe): vban to named pipe receptor independent implementation
* [vban-universal](https://github.com/SystemDisc/vban-universal): a multi-OS application to receive and send streams